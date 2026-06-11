# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/uncore-memory.json

Source group: `group-004504-95cf1ac0c5a5`
Grouped report: `Docs/researches/groups/group-004504-95cf1ac0c5a5_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/uncore-memory.json`
- Purpose: integrated memory controller (`iMC`) event definitions for DRAM command traffic, queueing, throttling, power states, and page-management behavior.
- Important symbols/configuration: key families are DRAM commands (`UNC_M_ACT_COUNT`, `UNC_M_CAS_COUNT.*`, `UNC_M_PRE_COUNT.*`, `UNC_M_DRAM_REFRESH.*`), controller operating modes (`UNC_M_MAJOR_MODES.*`), power management (`UNC_M_POWER_*`), and queue telemetry for reads/writes (`UNC_M_RPQ_*`, `UNC_M_WPQ_*`). `UNC_M_CLOCKTICKS` is a fixed uncore time base. Many events use masks to split one raw event into semantic subcases, especially `CAS_COUNT`, `MAJOR_MODES`, rank-specific `CKE`/throttle events, and preemption/precharge causes.
- Dependencies: depends on perf’s PMU-events schema and on the iMC PMU implementation for Jaketown. External consumers also need to know that some descriptions reference system programming state, inversion, and edge detect behavior not encoded directly in JSON.
- Integration role: supplies the memory-side counters needed to derive bandwidth, page efficiency, queue occupancy, latency proxies, ECC behavior, and controller power-throttle effects. This is the main uncore source for DRAM/channel analysis.
- Risks: several metrics are explicitly proxy metrics, not end-to-end latency. The file itself warns that `WPQ` average latency is not a direct write completion latency because writes can “post” before DRAM issue. There are also obvious documentation copy/paste issues: every `UNC_M_POWER_THROTTLE_CYCLES.RANK*` brief says “Rank 0,” even though the event names and masks enumerate ranks 0-7.
- Study notes: pair occupancy counters with `CYCLES_NE` for average queue depth and with `INSERTS` for queue lifetime estimates. Pair `ACT_COUNT`, `PRE_COUNT.PAGE_MISS`, and `CAS_COUNT` to reason about page-hit/miss behavior. Treat rank-filtered power events as per-rank selectors encoded via `UMask`, not as distinct mechanisms.
