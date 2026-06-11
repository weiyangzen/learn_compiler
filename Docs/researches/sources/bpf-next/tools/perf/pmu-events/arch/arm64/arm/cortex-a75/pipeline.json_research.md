# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/pipeline.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/pipeline.json`
Purpose: Cortex-A75 pipeline-stall/event catalog. Key symbols are standard `STALL_FRONTEND`/`STALL_BACKEND` plus raw-coded microarchitectural events `LF_STALL` (`0xC0`), `PTW_STALL` (`0xC1`), `D_LSU_SLOT_FULL` (`0xD3`), `LS_IQ_FULL` (`0xD8`), `DP_IQ_FULL` (`0xD9`), and `DE_IQ_FULL` (`0xDA`). Integration is via perf PMU-event ingestion, with this file mixing `ArchStdEvent` aliases and implementation-specific `EventCode`s; study risk is that vendor wording includes typos (`despatch`, `accpt_instr`) and the queue-full counters are cycle-style occupancy signals, not operation counts.
