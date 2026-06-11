# Research: sources/bpf-next/include/linux/fec.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fec.h`
- Purpose: platform data for Freescale/NXP FEC Ethernet controller instances.
- Important symbols: `struct fec_platform_data` with `phy_interface_t phy`, fixed `mac[ETH_ALEN]`, and `sleep_mode_enable()` callback.
- Dependencies/integration: consumed by platform/SoC board code and FEC driver code; depends on `<linux/phy.h>` for PHY interface enumeration.
- Risks/study notes: legacy platform-data path again; MAC and PHY mode are static boot-time configuration, not dynamic discovery.
