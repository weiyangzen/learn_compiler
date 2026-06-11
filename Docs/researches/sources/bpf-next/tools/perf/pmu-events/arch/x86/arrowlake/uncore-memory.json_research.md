# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-memory.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-memory.json`
- Purpose: Arrow Lake integrated memory-controller and free-running DRAM traffic events.
- Important symbols/configuration: two styles coexist. `imc_free_running_0/1` expose MC0/MC1 free-running counters with fixed counter IDs and `EventCode 0xff`; `iMC` exposes programmable controller events like `UNC_M_CAS_COUNT_{RD,WR}`, `UNC_M_{RD,WR,TOTAL}_DATA`, `ACT/PRE` commands, and experimental thermal states.
- Dependencies: depends on multiple PMU units (`imc_free_running_0`, `imc_free_running_1`, `iMC`) and `PerPkg: 1` package scope. Byte-transfer events are documented as 32-byte chunks, which matters for tooling that converts counts to bytes.
- Integration role: backbone for Arrow Lake DRAM bandwidth and row-command analysis from perf stat/list.
- Risks: free-running counters and programmable IMC counters measure related but not identical things; request counts can exceed actual DRAM commands because of merging; thermal events are explicitly experimental.
- Study notes: separate “request entering controller” from “CAS/ACT/PRE sent to DRAM” and from “data transferred.” That separation is the key modeling concept in this file.
