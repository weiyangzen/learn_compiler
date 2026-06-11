# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_link.h

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_link.h`
- Purpose: shared link-state model and firmware/driver translation macros for PHY config, pause, speed masks, FEC, and ethtool-request shadow state.
- Important symbols/configuration: `struct bnge_link_info`, `struct bnge_ethtool_link_info`, state macros like `BNGE_PHY_CFG_ABLE()`, `BNGE_LINK_IS_UP()`, `BNGE_AUTO_MODE()`, speed mask aliases, FEC capability/enabled masks, signal-mode constants, and function prototypes for link operations.
- Dependencies/integration: used by link, netdev, and HWRM code; depends on HSI enums/constants for PHY config/query formats.
- Risks/study notes: this header makes the firmware “speeds2” bitmasks first-class; much of the rest of the driver assumes those masks are authoritative. `phy_qcfg_resp` is cached in `bnge_link_info` and reused for VF/reporting paths.
