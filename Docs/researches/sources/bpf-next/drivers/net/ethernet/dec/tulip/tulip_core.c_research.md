# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/tulip_core.c

Source group: `group-002444-23d960311936`
Grouped report: `Docs/researches/groups/group-002444-23d960311936_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/tulip_core.c`
- Purpose: main Tulip PCI/netdev driver. It owns module parameters, chip tables, PCI IDs, probe/remove, open/close/up/down, TX path, multicast setup, ethtool/ioctl hooks, suspend/resume, and EEPROM/MAC/media bootstrap.
- Important symbols: `tulip_tbl[]`, `tulip_pci_tbl[]`, `tulip_init_one()`, `tulip_up()`, `tulip_down()`, `tulip_start_xmit()`, `tulip_tx_timeout()`, `private_ioctl()`, `set_rx_mode()`, `tulip_suspend()/resume()`.
- Dependencies/integration: orchestrates all helper files through function pointers and direct calls (`tulip_select_media`, `tulip_find_mii`, `pnic2_start_nway`, `pnic_do_nway`, `t21142_start_nway`, timer/work callbacks, interrupt/NAPI hooks). This is the integration hub for the Tulip subtree.
- Risks: very high chip-specific complexity, especially in `tulip_init_one()` and `tulip_up()`. EEPROM parsing includes multiple board/vendor quirks. Media selection, PHY setup, PCI tuning, WOL, and descriptor/ring management all converge here. One visible maintenance risk is inconsistent PNIC register programming patterns across files, which makes chip-specific regressions hard to reason about.
- Study notes: read in layers: `tulip_tbl[]` and PCI IDs first, then `tulip_init_one()`, then `tulip_up()/down()`, then TX/RX/filter/ioctl support. The chip table is the dispatcher for almost everything else.
