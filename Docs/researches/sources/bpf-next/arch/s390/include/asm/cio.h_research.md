# Research: sources/bpf-next/arch/s390/include/asm/cio.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/cio.h`
Purpose/role: core channel-I/O ABI header defining CCWs, IRBs, ESWs, CIWs, node descriptors, device IDs, pathmask helpers, DMA pool APIs, and CHSC utility prototypes. This is the central type contract for s390 subchannel/device I/O.

Dependencies/integration: heavily referenced by CCW drivers, CHSC, diagnostics, and transport-mode I/O. Risks/study notes: almost every struct is packed/aligned to match hardware blocks, `pathmask_to_pos()` relies on `ffs(mask)` and assumes at least one set bit, and the header mixes pure ABI structs with driver/service APIs.
