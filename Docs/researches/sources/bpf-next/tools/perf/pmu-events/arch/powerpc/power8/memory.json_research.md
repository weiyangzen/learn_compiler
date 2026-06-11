# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/memory.json

Source group: `group-004452-9b061a9f9954`
Grouped report: `Docs/researches/groups/group-004452-9b061a9f9954_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/memory.json`
- Purpose: POWER8 memory/pump-scope catalog for broader nest/memory locality behavior, including pump prediction correctness, memory-source events, and some translation-source events.
- Important symbols/config: `PM_*PUMP_*` families exist at all-data, demand-load, and scope-specific levels (`CHIP`, `GRP`, `SYS`); memory provenance includes `PM_DATA_FROM_LMEM/RMEM/DMEM/RL4`; translation-source events include `PM_DPTEG_FROM_*`; `PM_NEST_REF_CLK` has an explicit scaling note in the description.
- Dependencies: overlaps substantially with `cache.json` for some `PM_DATA_FROM_*` names, but emphasizes pump prediction and nest/memory behavior rather than cache-only reload accounting.
- Integration role: extends the architecture view from cache-source attribution to broader fabric/pump speculation and nest reference timing.
- Risks: duplicate event names across files are visible in this subset, so catalog consumers must reconcile overlaps carefully. Some descriptions embed required post-processing rules, e.g. `PM_NEST_REF_CLK` must be multiplied by 4.
- Study notes: read this as the “macro locality” companion to `cache.json`: cache focuses on where a reload came from, memory adds how the pump/fabric predicted and sourced it.
