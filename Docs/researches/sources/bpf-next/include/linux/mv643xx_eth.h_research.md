# Research: sources/bpf-next/include/linux/mv643xx_eth.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/mv643xx_eth.h`
- Purpose: platform-data contract for the Marvell MV643xx Ethernet driver.
- Important symbols: register-offset constants, shared/port device names, `struct mv643xx_eth_shared_platform_data`, `struct mv643xx_eth_platform_data`, PHY address macros.
- Dependencies/integration: couples platform/board code to the Ethernet driver using `platform_device`, `device_node`, PHY settings, SRAM descriptor locations, and queue sizing.
- Risks/study notes: many fields are override knobs rather than negotiated capabilities; invalid queue/SRAM sizing can likely break descriptor placement. MAC address override is conditional on being valid.
