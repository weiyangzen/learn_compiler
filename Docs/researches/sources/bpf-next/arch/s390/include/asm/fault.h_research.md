# Research: sources/bpf-next/arch/s390/include/asm/fault.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/fault.h`
Purpose/role: defines the `teid` union used to decode translation-exception information. The main fields are faulting address, fetch/store indication, and ASCE identifier.

Dependencies/integration: fault handlers can inspect `TEID_FSI_*` values without hand-decoding register bits. Study note: only the bitfield layout is present here; policy lives in the page-fault code.
