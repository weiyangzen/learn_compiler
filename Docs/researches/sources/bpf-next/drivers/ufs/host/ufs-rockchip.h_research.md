# Research: sources/bpf-next/drivers/ufs/host/ufs-rockchip.h

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-rockchip.h`
- Purpose: Rockchip private register/attribute definitions and host-private structure for the UFS variant.
- Important symbols/config: lane selectors (`SEL_TX_LANE*`, `SEL_RX_LANE*`), vendor MIB IDs (`VND_TX_*`, `VND_RX_*`), MPHY register offsets (`CMN_REG23`, `TRSV0_REG*`), and `struct ufs_rockchip_host`.
- Dependencies: intended for `ufs-rockchip.c`; assumes Linux GPIO/reset/clk types and UFS core types are visible from includers.
- Integration role: centralizes the controller- and MPHY-specific constants used by the init sequence and PM logic.
- Risks: mostly raw magic numbers with no explanatory comments on electrical meaning; `caps` field exists in the host struct but is not used in the visible implementation.
- Study notes: use as a register legend while following `ufs_rockchip_rk3576_phy_init()`.
