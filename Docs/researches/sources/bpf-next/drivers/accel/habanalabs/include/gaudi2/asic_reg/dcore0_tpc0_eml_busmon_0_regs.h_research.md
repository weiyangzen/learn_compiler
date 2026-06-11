# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_busmon_0_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_busmon_0_regs.h`
- Purpose: bus monitor register map for one EML/BMON instance associated with TPC0.
- Important symbols: configuration/reset/interrupt (`CR`, `REG_RESET`, `INT_CLR`), trigger thresholds, four start/end address windows, ID and user/attribute filters, capture/release controls, bandwidth/latency statistics, snapshots, and CoreSight identification registers.
- Dependencies/integration: fits into performance-debug tooling around the TPC data path; software can arm address/ID windows and later read captured counters or snapshots.
- Risks/study notes: counters and capture windows are stateful; snapshot and release semantics matter; the CoreSight ID tail confirms this is instrumentation hardware, not normal datapath control.
