# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/mdio_10g.c

Source group: `group-002640-014b7d991b8f`
Grouped report: `Docs/researches/groups/group-002640-014b7d991b8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/mdio_10g.c`
Purpose: shared clause 45 MDIO utility implementation for 10G PHY management, reset sequencing, autonegotiation, and generic liveness/link helpers.

Important symbols/configuration: `ef4_mdio_id_oui()` reconstructs the OUI from clause 45 ID layout; `ef4_mdio_reset_mmd()` and `ef4_mdio_wait_reset_mmds()` provide sleep-based reset polling; `ef4_mdio_check_mmds()` validates expected device presence via `MDIO_DEVS1/2` plus per-MMD responsiveness; `ef4_mdio_links_ok()` masks link expectations based on loopback and PHY mode; `ef4_mdio_set_link_ksettings()` only permits certain TP/autoneg changes; `ef4_mdio_an_reconfigure()` writes AN advertise/base-page and restarts AN.

Dependencies/integration role: uses `struct ef4_nic`, `efx->mdio`, `efx->phy_op`, loopback macros, flow-control helpers, and ethtool conversion helpers. It is the generic PHY control layer that device-specific PHY drivers such as `qt202x_phy.c` call for reset, liveness, loopback, and advertised-link management.

Risks: many helpers assume working MDIO read/write callbacks and valid `mmd_mask` contents. Error handling mixes negative MDIO read failures with register-value checks; callers must respect sleep context because reset helpers use `msleep()`. `ef4_mdio_set_link_ksettings()` is intentionally narrow and rejects non-TP or non-autoneg cases, which could surprise callers expecting fuller ethtool support.

Study notes: pay attention to how loopback mode prunes `mmd_mask` in `ef4_mdio_links_ok()`; that is a key policy bridge between MAC/PHY test modes and ordinary link-state interpretation.
