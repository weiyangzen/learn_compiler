# Research: sources/bpf-next/drivers/net/ethernet/apple/mace.c

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/apple/mace.c`
- Purpose: PowerMac MACE Ethernet driver using `macio` and DBDMA, with classic ring management and MACE-specific TX/RX error handling.
- Important symbols: `struct mace_data` tracks mapped MACE/DBDMA registers, rings, timeout state, selected port, and chip revision; `BROKEN_ADDRCHG_REV` gates special address/filter programming; `mace_reset`, `mace_open`, `mace_close`, `mace_xmit_start`, `mace_interrupt`, `mace_rxdma_intr`, `mace_tx_timeout` define the lifecycle and data path.
- Dependencies/integration: depends on `mace.h` for register layout, `macio`/OF for resources and MAC address, Linux netdev APIs, and legacy `virt_to_bus`. It registers as a `macio_driver` named `"mace"`.
- Risks: heavy reliance on old bus-address helpers and hand-built DBDMA descriptors; RX length accounting depends on MACE appending status bytes and on subtle Ethernet-vs-802.3 handling; `dummy_buf` allows RX DMA to continue even under allocation failure, so packet loss is masked rather than flow-controlled.
