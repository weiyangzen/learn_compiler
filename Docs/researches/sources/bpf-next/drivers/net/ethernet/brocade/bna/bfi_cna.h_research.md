# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi_cna.h

Source group: `group-002420-2873071dbebe`
Grouped report: `Docs/researches/groups/group-002420-2873071dbebe_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi_cna.h`
- Purpose: firmware ABI for CNA port control and CEE/DCBX/LLDP control-plane messages.
- Important symbols: port request/response enums and generic structs (`bfi_port_generic_req/rsp`, `bfi_port_get_stats_req`), plus CEE reset/get-config/get-stats messages and unions aggregating the H2I/I2H variants.
- Dependencies/integration: layers on `bfi.h` headers/address types and `bfa_defs_cna.h`. `bna_ioceth_init()` visibly attaches a CEE module elsewhere, so this header supplies that module’s wire types.
- Risks/study notes: all structs are packed and DMA-address carrying requests must match firmware endianness/layout exactly. The header is declarative only; behavior and validation live outside the visible subset.
