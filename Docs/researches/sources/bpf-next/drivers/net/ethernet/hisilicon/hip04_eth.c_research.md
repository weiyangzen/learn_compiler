# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hip04_eth.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hip04_eth.c`
- Purpose: platform Ethernet driver for HIP04/HI13X1 GMAC/PPE hardware with mixed RX/TX NAPI cleanup, descriptor rings, coalescing timer, and PHY integration.
- Important symbols: large register/descriptor definitions vary under `CONFIG_HI13X1_GMAC`; `hip04_mac_start_xmit()` posts TX descriptors and uses BQL/coalescing; `hip04_rx_poll()` handles both RX packets and TX reclaim; `hip04_config_fifo()`/`hip04_config_port()` program PPE/GMAC; `hip04_mac_probe()` wires OF resources, syscon, IRQ, PHY, and rings.
- Dependencies/integration: depends on platform resources, syscon/regmap, OF PHY plumbing, hrtimer, and NAPI; single-file standalone driver selected by `HIP04_ETH`.
- Risks/study notes: code has compile-time SoC divergence; TX completion is detected by hardware clearing `send_addr`; RX processing uses preallocated frags and rebuilds SKBs in-place; reset paths (`hip04_timeout_task`) fully stop/open the interface rather than partially recovering.
