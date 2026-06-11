# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/pipeline.json

Source group: `group-004454-fee76406adb2`
Grouped report: `Docs/researches/groups/group-004454-fee76406adb2_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/pipeline.json`
Purpose: a Power9 event table centered on core pipeline state, completion/dispatch stalls, marked translation support, high-level throughput counters, and some memory-source events. It provides many of the foundational counters for the CPI formulas in `metrics.json`.

Important symbols: top-level execution counters (`PM_INST_CMPL`, `PM_RUN_CYC`, `PM_RUN_INST_CMPL`, `PM_1PLUS_PPC_DISP`, `PM_FXU_FIN`, `PM_FLOP_CMPL`), completion/ICT stall reasons (`PM_CMPLU_STALL*`, `PM_ICT_NOSLOT_*`, `PM_NTC_*`), translation counters (`PM_DTLB_MISS`, `PM_TLB_MISS`, `PM_IERAT_RELOAD`, `PM_DPTEG_FROM_*`, `PM_DERAT_MISS_*`), and source/locality counters like `PM_DATA_FROM_DMEM` and `PM_DATA_FROM_RL2L3_MOD`. Dependencies are dense with `metrics.json`, which uses these as primary denominators and CPI-stack ingredients.

Integration role: this is the structural backbone for performance accounting. It defines the canonical throughput denominators and many stall categories that derived metrics normalize against `PM_RUN_INST_CMPL`.

Risks: there are placeholder entries (`PM_DUMMY1_REMOVE_ME`, `PM_DUMMY2_REMOVE_ME`) that should not be mistaken for stable events. Some event names overlap conceptually with entries elsewhere, so category membership is not unique; consumers should resolve by exact symbol, not filename. As with the rest of Power9, marked and non-marked variants must not be mixed casually.

Study notes: start here when reconstructing the CPI stack, because it contains the base cycle/instruction counters and major stall axes. Then cross-reference into `metrics.json` to see which of these raw counters are actually composed into user-facing diagnoses.
