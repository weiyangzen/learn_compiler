# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/other.json

Source group: `group-004454-fee76406adb2`
Grouped report: `Docs/researches/groups/group-004454-fee76406adb2_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/other.json`
Purpose: the largest miscellaneous Power9 event inventory, containing branch-prediction internals, LSU behavior, prefetch, TM, L2/L3 machine usage, translation, marked latencies, queue occupancy, and many special-purpose counters. It is the broad fallback catalog for events not grouped elsewhere.

Important symbols: event families include branch prediction (`PM_BR_*`, `PM_TAGE_*`, `PM_BTAC_*`), translation/page walk (`PM_RADIX_PWC_*`, `PM_IPTEG_*`, `PM_DPTEG_*`, `PM_IERAT_*`, `PM_DSLB_MISS`, `PM_ISLB_MISS`), memory hierarchy and machine usage (`PM_L2_*`, `PM_L3_*`, `PM_RC_USAGE`, `PM_CO_USAGE`, `PM_SN_USAGE`), TM (`PM_TM_*`), and marked latency/source counters (`PM_MRK_*`, many with `_CYC`). Dependencies are extensive: `metrics.json` relies on many symbols here, especially marked latency numerators/denominators and branch/core counters.

Integration role: this file fills most gaps left by the narrower category files. It is effectively a shared reservoir of raw counters for locality, stall attribution, sampling, queue pressure, transactional memory, and microarchitectural state.

Risks: because it is huge and heterogeneous, accidental duplicate meaning, near-duplicate naming, and category confusion are real hazards. Some descriptions explicitly say “Doesn't occur” or indicate placeholders/special behaviors, so presence in the table does not guarantee practical usefulness. HPT-vs-Radix dual naming (`16G_1G`, `16M_2M`) also requires interpretation discipline.

Study notes: learn this file by family, not linearly. The most reusable clusters for analysis are branch prediction, L2/L3 dispatch/miss machinery, marked latency events, and translation-mode/page-walk events.
