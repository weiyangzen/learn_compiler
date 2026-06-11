# Research: sources/bpf-next/arch/arm64/include/asm/por.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/por.h`
Purpose: tiny helper layer for Permission Overlay Extension register decoding. `POR_EL0_INIT` seeds key 0 as `POE_RWX`, and `por_elx_allows_read/write/exec()` extract a 4-bit permission slot with `POR_ELx_PERM_GET()`. Integration: used by `pgtable.h` access-permission checks; risk is entirely in keeping pkey slot numbering consistent with PTE PO-index encoding.
