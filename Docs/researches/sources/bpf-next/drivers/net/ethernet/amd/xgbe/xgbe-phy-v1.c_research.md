# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-phy-v1.c

Source group: `group-002389-366a1cd61207`
Grouped report: `Docs/researches/groups/group-002389-366a1cd61207_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-phy-v1.c`
- Purpose: PHY implementation for v1/platform-style backplane SerDes, centered on KR/KX mode programming via direct PCS/SerDes register writes and device properties.
- Important symbols: `struct xgbe_phy_data` stores per-speed SerDes tuning arrays; mode setters `xgbe_phy_kr_mode`, `xgbe_phy_kx_2500_mode`, `xgbe_phy_kx_1000_mode`; `xgbe_phy_init` loads device properties and supported modes; `xgbe_init_function_ptrs_phy_v1` exports the implementation.
- Dependencies/config: relies on firmware/device properties like `amd,speed-set`, `amd,serdes-*`, MDIO PCS registers, and SIR/RXTX register blocks. Only two speed-set combinations are accepted: `1000/10000` and `2500/10000`.
- Integration role: plugged into the generic MDIO layer via `pdata->vdata->init_function_ptrs_phy_impl`, providing hardware-specific mode switches, AN outcome interpretation, and KR training hooks.
- Risks: property parsing is strict; malformed or missing platform properties fail initialization. Mode support is intentionally narrow, so bad speed/mode combinations return `XGBE_MODE_UNKNOWN` and propagate as link config failure.
- Study notes: switching modes performs PCS power cycles plus SerDes rate-change sequences; link status is simple PCS latch-low polling with no external PHY/SFP complexity.
