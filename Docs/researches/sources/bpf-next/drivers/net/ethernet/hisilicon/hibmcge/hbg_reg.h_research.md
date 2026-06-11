# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_reg.h

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_reg.h`
- Purpose: register map, bitfields, descriptor layouts, and protocol enums for `hibmcge`.
- Important symbols: all MMIO offsets for spec/MDIO/GMAC/PCU/message windows; interrupt mask bits; `enum hbg_port_mode`; descriptor structs `hbg_tx_desc`/`hbg_rx_desc`; RX parse/error bitfields and packet-type enums.
- Dependencies/integration: foundational ABI/header for every hardware-facing source file; tracepoints decode RX descriptors with these fields.
- Risks/study notes: this is the hardware/software contract; any stats/trace/IRQ/MDIO behavior should be cross-checked here first.
