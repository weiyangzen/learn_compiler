# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/frontend.json

Source group: `group-004452-9b061a9f9954`
Grouped report: `Docs/researches/groups/group-004452-9b061a9f9954_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/frontend.json`
- Purpose: POWER8 frontend and branch event catalog covering branch outcomes, instruction-source locality, IERAT/ITLB behavior, and instruction pump prediction.
- Important symbols/config: key families are `PM_BR_*`, `PM_INST_FROM_*`, `PM_IERAT_RELOAD*`, `PM_ITLB_MISS`, `PM_L1_ICACHE_MISS`, `PM_L1_ICACHE_RELOADED_*`, and pump-scope events (`*_PUMP_*`).
- Dependencies: many descriptions mention `MMCR1[17]`, indicating configuration-dependent inclusion of prefetches in instruction-source events.
- Integration role: provides the raw ingredients for frontend miss-rate, instruction locality, and branch-prediction analysis on POWER8.
- Risks: symbol overlap is high: `PM_INST_CMPL`, `PM_INST_DISP`, and various `PM_INST_FROM_*` names can collide conceptually with other files or other generations. Some descriptions are terse or inconsistent.
- Study notes: the file mixes classic branch counters with a detailed instruction-reload provenance lattice; the latter mirrors the data-side structure seen in `cache.json`.
