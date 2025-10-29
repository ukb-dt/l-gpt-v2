<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>Ukb-Fractal — Simple Tree Topology</title>
<script src="https://cdn.tailwindcss.com"></script>
<style>
  body { background:#071026; color:#e6eef8; font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; }
  svg { width:100%; height:100%; display:block; }
  .node { cursor: pointer; transition: transform .08s ease; }
  .node:hover { transform: translateY(-3px); }
  .label { font-size:12px; fill:#e6eef8; text-anchor:middle; pointer-events:none; }
  .muted { fill:#9fb3c9; }
  input[type="range"]{ -webkit-appearance:none; height:6px; border-radius:999px; background:#0f1720; }
  input[type="range"]::-webkit-slider-thumb { -webkit-appearance:none; width:16px; height:16px; border-radius:50%; background:#fff; box-shadow:0 2px 6px rgba(0,0,0,.4); }
  button { font-size:12px; }
</style>
</head>
<body>

<main class="max-w-5xl mx-auto p-6">
  <header class="flex items-center gap-4 mb-4">
    <div class="w-12 h-12 rounded-lg bg-gradient-to-br from-indigo-600 to-violet-500 flex items-center justify-center text-white">
      <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M12 2v20M2 12h20" stroke-linecap="round" stroke-linejoin="round"/></svg>
    </div>
    <div>
      <h1 class="text-xl font-semibold">Ukb-Fractal — Simple Tree Topology</h1>
      <p class="text-sm text-slate-300 mt-1">Clear: nodes = levels, edges = parent→child. Three knobs control obvious visual quantities.</p>
    </div>
  </header>

  <section class="grid grid-cols-1 lg:grid-cols-3 gap-6">
    <!-- SVG tree -->
    <div class="lg:col-span-2 bg-[#07162a] rounded-xl p-4 border border-slate-800">
      <div class="mb-3 flex items-center justify-between">
        <div>
          <h2 class="text-sm font-medium">Topology (vertical)</h2>
          <div class="text-xs text-slate-400">Click any node to collapse/expand its subtree. The main path is obvious: Soil → Roots → Trunk → Branches → Canopy.</div>
        </div>
        <div class="text-xs text-slate-400">Nodes: labeled. Edges: thickness = Energy. Trunk radius = Compression. Branch count = Divergence.</div>
      </div>

      <div id="canvas" class="w-full h-[520px] bg-gradient-to-b from-slate-900/20 to-transparent rounded-md p-4">
        <svg id="tree" viewBox="0 0 900 520" preserveAspectRatio="xMidYMid meet">
          <g id="edges" />
          <g id="nodes" />
        </svg>
      </div>
    </div>

    <!-- Controls -->
    <aside class="space-y-4">
      <div class="bg-slate-800 p-3 rounded-lg border border-slate-700">
        <h3 class="text-xs font-semibold mb-2">Big knobs (one glance = meaning)</h3>

        <label class="text-[12px] text-slate-300 flex justify-between">Energy <span id="energyVal" class="font-mono">50</span></label>
        <input id="energy" type="range" min="1" max="100" value="50" class="w-full mb-3" />

        <label class="text-[12px] text-slate-300 flex justify-between">Compression (trunk bottleneck) <span id="compressVal" class="font-mono">50</span></label>
        <input id="compress" type="range" min="1" max="100" value="50" class="w-full mb-3" />

        <label class="text-[12px] text-slate-300 flex justify-between">Divergence (children per node) <span id="divergeVal" class="font-mono">2</span></label>
        <input id="diverge" type="range" min="1" max="4" value="2" class="w-full mb-2" />
        <div class="text-[11px] text-slate-400">Integer branching factor. Keep it low for clarity.</div>
      </div>

      <div class="bg-slate-800 p-3 rounded-lg border border-slate-700">
        <h3 class="text-xs font-semibold mb-2">Presets</h3>
        <div class="flex gap-2">
          <button id="presetBalanced" class="px-3 py-1 rounded bg-indigo-600 text-white">Balanced</button>
          <button id="presetEncode" class="px-3 py-1 rounded bg-emerald-600 text-white">Encoder-ish</button>
          <button id="presetDecode" class="px-3 py-1 rounded bg-pink-600 text-white">Decoder-ish</button>
        </div>
      </div>

      <div class="bg-slate-800 p-3 rounded-lg border border-slate-700 text-xs text-slate-400">
        Click any node to collapse its subtree. This is intentionally simple — if this layout still doesn’t match the topology you want, tell me which of these you actually mean and I’ll give that:  
        <ul class="list-disc ml-4 mt-2">
          <li>Directed acyclic graph with explicit edge lengths</li>
          <li>Phylogenetic tree with branch distances</li>
          <li>Filesystem-style collapsible tree with variable depth</li>
        </ul>
      </div>
    </aside>
  </section>

  <footer class="mt-6 text-xs text-slate-400">No glitter. No overengineering. Just topology.</footer>
</main>

<script>
/* ---------- Simple tree renderer ---------- */

/* Config: 5 levels fixed */
const LEVELS = ['Soil (θ′)', 'Roots (θ)', 'Trunk (Σ)', 'Branches (h(t))', 'Canopy (ΔS)'];
const MAX_DEPTH = LEVELS.length - 1;

let state = {
  energy: 50,      // 1..100 -> edge thickness mapping
  compress: 50,    // 1..100 -> trunk radius mapping (inverse)
  diverge: 2       // children per internal node (integer 1..4)
};

/* DOM refs */
const svg = document.getElementById('tree');
const nodesG = document.getElementById('nodes');
const edgesG = document.getElementById('edges');
const energyIn = document.getElementById('energy');
const compressIn = document.getElementById('compress');
const divergeIn = document.getElementById('diverge');
const energyVal = document.getElementById('energyVal');
const compressVal = document.getElementById('compressVal');
const divergeVal = document.getElementById('divergeVal');

/* Simple tree data structure with explicit parent-children and collapsed flag */
let idCounter = 0;
function makeNode(depth) {
  return {
    id: 'n' + (idCounter++),
    depth,
    collapsed: false,
    children: []
  };
}

/* Build a tidy full tree with fixed levels and branching factor */
function buildTree(branchFactor) {
  idCounter = 0;
  function recurse(d) {
    const node = makeNode(d);
    if (d < MAX_DEPTH) {
      for (let i=0;i<branchFactor;i++) node.children.push(recurse(d+1));
    }
    return node;
  }
  return recurse(0);
}

/* Compute positions for vertical layout (simple even spacing) */
function layoutVertical(root) {
  const positions = [];
  const edges = [];

  // Compute horizontal slots for leaves by counting leaf nodes under each subtree
  function countLeaves(n) {
    if (!n.children.length || n.collapsed) return 1;
    let s = 0;
    for (const c of n.children) s += countLeaves(c);
    return s;
  }
  const totalLeaves = countLeaves(root);

  const left = 80, right = 820;
  const unit = (right - left) / totalLeaves;
  const levelHeight = 420 / (MAX_DEPTH + 1);

  let cursor = left;
  function place(n) {
    if (!n.children.length || n.collapsed) {
      const x = cursor + unit/2;
      const y = 40 + n.depth * levelHeight;
      positions.push({ id: n.id, x, y, depth: n.depth, node: n });
      cursor += unit;
      return { x, y };
    } else {
      // place children first to center parent
      const childPositions = [];
      for (const c of n.children) {
        const p = place(c);
        childPositions.push(p);
        edges.push({ from: n.id, to: c.id });
      }
      // center parent above children
      const minX = childPositions[0].x;
      const maxX = childPositions[childPositions.length - 1].x;
      const x = (minX + maxX) / 2;
      const y = 40 + n.depth * levelHeight;
      positions.push({ id: n.id, x, y, depth: n.depth, node: n });
      return { x, y };
    }
  }

  cursor = left;
  place(root);
  return { positions, edges };
}

/* Draw helpers */
function clear() { nodesG.innerHTML=''; edgesG.innerHTML=''; }

function drawTree(root) {
  clear();
  const { positions, edges } = layoutVertical(root);
  const posMap = {};
  positions.forEach(p => posMap[p.id] = p);

  // draw edges first (so nodes sit on top)
  const edgeWidth = mapRange(state.energy, 1, 8); // px
  edges.forEach(e => {
    const a = posMap[e.from], b = posMap[e.to];
    if (!a || !b) return;
    // simple cubic curve
    const cx1 = a.x, cy1 = a.y + 18;
    const cx2 = b.x, cy2 = b.y - 18;
    const d = `M ${a.x} ${a.y} C ${cx1} ${cy1} ${cx2} ${cy2} ${b.x} ${b.y}`;
    const path = document.createElementNS('http://www.w3.org/2000/svg','path');
    path.setAttribute('d', d);
    path.setAttribute('stroke', '#3bd6c6');
    path.setAttribute('fill', 'none');
    path.setAttribute('stroke-width', edgeWidth.toFixed(2));
    path.setAttribute('stroke-linecap', 'round');
    edgesG.appendChild(path);
  });

  // draw nodes
  positions.forEach(p => {
    const g = document.createElementNS('http://www.w3.org/2000/svg','g');
    g.setAttribute('transform', `translate(${p.x},${p.y})`);
    g.classList.add('node');

    // radius logic:
    // base radii by depth for clarity
    const baseR = [20,14,12,10,9];
    let r = baseR[p.depth] || 8;
    // trunk bottleneck mapping: compression 1..100 -> trunk radius 28..6 (inverse)
    if (p.depth === 2) {
      r = mapInverse(state.compress, 6, 28);
    }
    // slight visual emphasis for roots when energy high
    if (p.depth === 1) r += Math.round((state.energy - 50)/25);

    // color palette by depth for immediate reading
    const pal = ['#ffb545','#34d399','#7c3aed','#f472b6','#60a5fa'];
    const circle = document.createElementNS('http://www.w3.org/2000/svg','circle');
    circle.setAttribute('r', r.toFixed(1));
    circle.setAttribute('fill', pal[p.depth] || '#999');
    circle.setAttribute('stroke', '#021018');
    circle.setAttribute('stroke-width', '1.5');
    g.appendChild(circle);

    // label
    const label = document.createElementNS('http://www.w3.org/2000/svg','text');
    label.setAttribute('y', r + 14);
    label.setAttribute('class','label');
    label.textContent = LEVELS[p.depth].split(' ')[0]; // short label (Soil, Roots, etc.)
    g.appendChild(label);

    // small quantitative tag (depth number) muted
    const q = document.createElementNS('http://www.w3.org/2000/svg','text');
    q.setAttribute('y', -r - 6);
    q.setAttribute('class','label muted');
    q.setAttribute('font-size','10');
    q.textContent = `d=${p.depth}`;
    g.appendChild(q);

    // click to toggle subtree
    g.addEventListener('click', (ev) => {
      ev.stopPropagation();
      // find node object and toggle collapsed
      p.node.collapsed = !p.node.collapsed;
      drawTree(root);
    });

    nodesG.appendChild(g);
  });
}

/* mapping helpers */
function mapRange(v, a, b){ return a + (v/100)*(b-a); }
function mapInverse(v, a, b){ // v=1..100 -> maps inverse so high v -> small number
  const t = 1 - (v-1)/99; // 0..1
  return a + t*(b-a);
}

/* UI wiring */
const root = buildTree(state.diverge);

function refreshUI(){
  energyVal.textContent = state.energy;
  compressVal.textContent = state.compress;
  divergeVal.textContent = state.diverge;
}

/* input handlers */
energyIn.addEventListener('input', (e)=>{ state.energy = +e.target.value; refreshUI(); drawTree(root); });
compressIn.addEventListener('input', (e)=>{ state.compress = +e.target.value; refreshUI(); drawTree(root); });
divergeIn.addEventListener('input', (e)=>{ state.diverge = Math.max(1, Math.round(+e.target.value)); divergeIn.value = state.diverge; refreshUI(); 
  // rebuild tree with new branching factor and redraw
  const newRoot = buildTree(state.diverge);
  // preserve collapsed state where possible by copying root.collapsed flags minimally (simple: use new root)
  Object.assign(root, newRoot); // replace structure
  drawTree(root);
});

/* presets */
document.getElementById('presetBalanced').addEventListener('click', ()=>{
  state.energy=50; state.compress=50; state.diverge=2;
  energyIn.value=50; compressIn.value=50; divergeIn.value=2;
  const newRoot = buildTree(state.diverge); Object.assign(root, newRoot); refreshUI(); drawTree(root);
});
document.getElementById('presetEncode').addEventListener('click', ()=>{
  state.energy=75; state.compress=30; state.diverge=1;
  energyIn.value=75; compressIn.value=30; divergeIn.value=1;
  const newRoot = buildTree(state.diverge); Object.assign(root, newRoot); refreshUI(); drawTree(root);
});
document.getElementById('presetDecode').addEventListener('click', ()=>{
  state.energy=30; state.compress=80; state.diverge=3;
  energyIn.value=30; compressIn.value=80; divergeIn.value=3;
  const newRoot = buildTree(state.diverge); Object.assign(root, newRoot); refreshUI(); drawTree(root);
});

/* initial render */
refreshUI();
drawTree(root);

/* click outside collapses nothing (but prevents accidental drag selection) */
document.getElementById('canvas').addEventListener('click',(e)=>{ /* noop */ });

</script>
</body>
</html>

