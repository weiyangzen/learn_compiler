# Research: sources/bpf-next/drivers/net/ethernet/altera/altera_sgdmahw.h

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/altera/altera_sgdmahw.h`
- Hardware definition header for SGDMA descriptor and CSR layouts plus the associated status/control bits.
- Important symbols: `struct sgdma_descrip`, `struct sgdma_csr`, descriptor status/control bit masks, CSR bit masks, and offset helpers (`sgdma_csroffs`, `sgdma_descroffs`).
- Dependencies: standard integer types and `BIT()` macro availability through including C files.
- Integration role: low-level register/descriptor ABI consumed by `altera_sgdma.c`.
- Risks/study notes: descriptor is `__packed`, so any host-side assumptions about natural alignment are invalid; receive semantics overload descriptor `status` with packet/error reporting and `control` with ownership/EOP behavior, which is central to debugging SGDMA stalls.
