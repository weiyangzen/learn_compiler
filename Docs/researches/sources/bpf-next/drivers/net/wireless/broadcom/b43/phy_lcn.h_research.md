# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_lcn.h

Source group: `group-002774-0b86aa7233cd`
Grouped report: `Docs/researches/groups/group-002774-0b86aa7233cd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_lcn.h`
Purpose: minimal LCN-PHY register and state definitions.

Important symbols/configuration:
- Register definitions for AFE control, RF control blocks, and LCN table access: `B43_PHY_LCN_AFE_CTL1/2`, `B43_PHY_LCN_RF_CTL1..7`, `B43_PHY_LCN_TABLE_ADDR/DATA*`.
- `struct b43_phy_lcn` tracks hardware power-control capability flags and current TX power index.
- Exposes `b43_phyops_lcn`.

Dependencies:
- Includes `phy_common.h`.

Integration role:
- Provides the register namespace and state layout required by `phy_lcn.c`.
- Defines the small `dev->phy.lcn` payload used during init/rfkill/power setup.

Risks:
- State is intentionally sparse; much operational state lives only in hardware or transient locals in `phy_lcn.c`.
- Capability fields (`hw_pwr_ctl`, `hw_pwr_ctl_capable`) matter, but the implementation currently does little with full HW power control.

Study notes:
- This header is mostly a thin binding layer; the interesting behavior lives in `phy_lcn.c`.
- Useful as a checklist of which RF/AFE blocks LCN code directly manipulates.
