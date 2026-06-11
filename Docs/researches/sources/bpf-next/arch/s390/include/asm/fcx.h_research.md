# Research: sources/bpf-next/arch/s390/include/asm/fcx.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/fcx.h`
Purpose/role: transport-mode I/O descriptor/header definitions and assembly helpers for TCWs, TIDAWs, TSBs, DCWs, and TCCBs. It also declares construction/finalization helpers like `tcw_init()`, `tccb_add_dcw()`, and `tcw_add_tidaw()`.

Dependencies/integration: used by CCW transport-mode drivers and ties into DMA64/CIO concepts. Risks/study notes: these are hardware-block layouts with exact packing/alignment, and many flag macros encode fields in non-obvious bit positions taken directly from the architecture.
