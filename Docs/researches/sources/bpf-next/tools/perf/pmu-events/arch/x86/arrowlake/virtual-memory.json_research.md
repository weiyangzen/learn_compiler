# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/virtual-memory.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/virtual-memory.json`
- Purpose: Arrow Lake TLB/page-walk catalog covering load, store, and instruction-side translation behavior.
- Important symbols/configuration: major families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB*`, `LD_BLOCKS.DTLB_MISS`, `LD_HEAD.DTLB_MISS*`, `PAGE_WALKER_LOADS.*`, and `TLB_FLUSHES.STLB_ANY`. As in pipeline data, the same event names often differ across `cpu_core`, `cpu_atom`, and `cpu_lowpower`.
- Dependencies: perf hybrid PMU selection via `Unit`; page-walk activity metrics depend on counter masks and on model-specific event codes (`0x08/0x49/0x85` for atom/lowpower, `0x11/0x12/0x13` on core).
- Integration role: enables perf to expose VM-translation costs, STLB hit rates, and page-walk size breakdowns for Arrow Lake.
- Risks: same event name can mean different encodings and sampling defaults by unit; some descriptions explicitly include software prefetches or EPT-walk intervals, so counts are not always “demand-only.”
- Study notes: the file is organized by access type first, then by walk phase: miss causing walk, STLB hit, walk active, walk completed by page size, and walk pending.
