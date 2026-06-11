# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/memory.json

Source group: `group-004454-fee76406adb2`
Grouped report: `Docs/researches/groups/group-004454-fee76406adb2_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/memory.json`
Purpose: a compact Power9 memory/locality table containing bandwidth-adjacent timing, load-source counters, overflow/rewind state, and LSU reject information. Like other category files here, it is a selective slice rather than a full domain catalog.

Important symbols: data-source counters (`PM_DATA_FROM_DL2L3_SHR`, `..._DL2L3_MOD`, `..._L3`, `..._L2_*`), bookkeeping counters (`PM_NEST_REF_CLK`, `PM_RUN_SPURR`, `PM_LD_CMPL`), marked-run state (`PM_MRK_RUN_CYC`, `PM_MRK_ST_CMPL`), and reject/backpressure events (`PM_LSU_REJECT_ERAT_MISS`, `PM_LRQ_REJECT`). Dependencies are direct with `metrics.json`, especially locality and reject-rate formulas.

Integration role: provides base counters for memory locality, load completion, and some nest-clock context. It is one of the simpler raw-event sources feeding derived percentages and ratios.

Risks: this file alone does not define the full memory hierarchy vocabulary used by `metrics.json`; several needed symbols are distributed across `other.json` and `pipeline.json`. Small category size also increases the chance of assuming absence means unsupported, when it may simply be defined elsewhere.

Study notes: the visible structure is mostly “source of data reload” plus a few control counters. Pair it mentally with `metrics.json` to see which of these counters are actually operationally important.
