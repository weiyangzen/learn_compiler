# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/uncore-memory.json

Source group: `group-004532-0a21c2eb16fb`
Grouped report: `Docs/researches/groups/group-004532-0a21c2eb16fb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/uncore-memory.json`

- Purpose: Tiger Lake integrated memory-controller free-running counters for DRAM read, write, and total request traffic.
- Important symbols/configuration:
  - Two units are modeled: `imc_free_running_0` and `imc_free_running_1`, each with `TOTAL_REQCOUNT`, `RDCAS_COUNT`, and `WRCAS_COUNT`.
  - All events use `EventCode: 0xff`; differentiation is via `UMask` and `Unit`.
  - `PerPkg: "1"` indicates package-level scope.
  - Descriptions explicitly define the counting granularity as 64-byte DRAM transfers/requests.
- Dependencies/integration:
  - These are raw bandwidth sources for package/system memory analysis; they complement the ARB request/occupancy signals in `uncore-interconnect.json`.
  - Their unit naming suggests perf must bind to specific IMC free-running PMUs rather than core PMUs.
- Risks:
  - `TOTAL_REQCOUNT` counts entering requests, while write combining means it is not identical to final DRAM write-transfer count.
  - Dual-unit layout implies consumers must aggregate both controllers for package totals.
  - Free-running counters may behave differently from programmable generic PMU events, so tooling must know the PMU type.
- Study notes:
  - `RDCAS` and `WRCAS` are direct traffic-volume primitives; the descriptions are precise enough to avoid guessing about read/write semantics.
  - The uniform `0xff` encoding is a hint that PMU unit identity matters as much as the event code.
