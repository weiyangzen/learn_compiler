# Research: sources/bpf-next/drivers/net/ethernet/renesas/sh_eth.c

Source group: `group-002633-ae21202c2363`
Grouped report: `Docs/researches/groups/group-002633-ae21202c2363_research.md`

## `sources/bpf-next/drivers/net/ethernet/renesas/sh_eth.c`
- Purpose: legacy SuperH/R-Car Ethernet driver supporting many Renesas/SuperH MAC variants behind a shared netdev implementation, with per-SoC capability tables and optional TSU support.
- Important symbols/configuration: large `sh_eth_cpu_data` tables describe reset methods, register layouts, interrupt masks, and feature bits per SoC; `sh_eth_ring_init()/sh_eth_ring_format()` build classic RX/TX descriptor rings; `sh_eth_dev_init()/sh_eth_dev_exit()` program the MAC/DMA; `sh_eth_interrupt()` + `sh_eth_poll()` implement IRQ/NAPI; `sh_eth_tsu_*` manages multicast/VLAN filtering via TSU CAM.
- Dependencies: depends heavily on `sh_eth.h` for register indices, descriptor/status bits, CPU capability flags, and private-state layout; uses Linux MDIO bitbang, phylib, runtime PM, ethtool, VLAN, OF MDIO, DMA, and NAPI.
- Integration role: `sh_eth_drv_probe()` chooses the SoC profile from platform ID or DT compatible, maps the main and optional TSU resource, creates an MDIO bus, registers the netdev, and exposes optional TSU-backed multicast/VLAN filtering and WoL.
- Risks: one driver body serves multiple incompatible register maps, so capability flags are correctness-critical; reset/open/close paths must preserve variant-specific state such as TSU, RMII select, and MAC registers; RX path contains variant-specific descriptor-status interpretation (`csmr` right-shift quirk).
- Study notes: understand the architecture through `sh_eth_cpu_data`, then read `sh_eth_drv_probe()`, `sh_eth_open()`, `sh_eth_dev_init()`, `sh_eth_interrupt()/sh_eth_poll()`, and only then the TSU helper block.
