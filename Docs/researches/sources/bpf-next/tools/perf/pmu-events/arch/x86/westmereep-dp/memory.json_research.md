# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/memory.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/memory.json`
This file is a large offcore-response filter matrix plus one local memory-alignment event (`MISALIGN_MEM_REF.STORE`). Most entries share `EventCode "0xB7, 0xBB"` and program `MSRIndex "0x1a6,0x1a7"` with per-alias `MSRValue`, covering request classes such as `ANY_DATA`, `ANY_IFETCH`, `ANY_REQUEST`, `ANY_RFO`, `COREWB`, `DATA_IFETCH`, `DATA_IN`, `DEMAND_*`, `PF_*`, and `PREFETCH`, with DP-specific response buckets like `ANY_DRAM_AND_REMOTE_FWD`, `OTHER_LOCAL_DRAM`, and `REMOTE_DRAM`. Integration-wise this is the fine-grained latency/locality lookup table perf uses when translating a human alias into an offcore filter. Main risk is copy/paste error in the repetitive matrix; visibly, the `PF_RFO` and `PF_IFETCH` description/name pairings are swapped in one block, so those aliases deserve verification before relying on them.
