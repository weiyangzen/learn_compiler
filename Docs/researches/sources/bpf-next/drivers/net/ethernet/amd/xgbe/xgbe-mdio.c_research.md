# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-mdio.c

Source group: `group-002389-366a1cd61207`
Grouped report: `Docs/researches/groups/group-002389-366a1cd61207_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-mdio.c`
- Purpose: implements the generic PHY/autonegotiation state machine independent of specific PHY hardware generation, including CL37/CL73 interrupt flow, mode switching, link status tracking, and fixed-link configuration.
- Important symbols: mode helpers (`xgbe_kr_mode`, `xgbe_kx_2500_mode`, etc.), AN control (`xgbe_an_restart`, `xgbe_an_disable_all`), CL37/CL73 state machines, `xgbe_phy_config_aneg`, `xgbe_phy_status`, and `xgbe_init_function_ptrs_phy`.
- Dependencies/config: depends on `pdata->phy_if.phy_impl` for hardware-specific behavior, MDIO accessors (`XMDIO_READ/WRITE`), AN IRQ/workqueues, and ethtool link settings stored in `pdata->phy.lks`.
- Integration role: serves as the common PHY control layer used by both PHY-v1 and PHY-v2 implementations. ethtool and open/restart flows call into this layer for validation, AN restart, and link resolution.
- Risks: logic is stateful across several fields (`an_state`, `an_result`, `kr_state`, `kx_state`, `parallel_detect`, `an_start`); incorrect reset/restart sequencing could strand the port. Link timeout logic intentionally waits around KR training, so pathologies there can delay recovery.
- Study notes: fixed-speed mode bypasses AN but still uses PHY implementation mode mapping; CL73 incompatible-link handling can flip between KR and KX modes and immediately restart negotiation.
