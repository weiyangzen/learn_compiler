# Research: sources/bpf-next/arch/s390/include/asm/clp.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/clp.h`
Purpose/role: defines Call Logical Processor request/response headers and the SLPC request/response block format. Key constants are `CLP_BLK_SIZE`, `CLP_SLPC`, `CLP_LPS_*`, and the `CLP_RC_*` response codes.

Dependencies/integration: used by CLP call sites that need architected request pages and parsed response blocks. Study note: all request/response structs are packed and sized to the page-based CLP protocol.
