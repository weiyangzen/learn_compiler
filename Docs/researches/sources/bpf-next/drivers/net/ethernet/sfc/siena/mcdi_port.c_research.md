# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port.c

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port.c`
- Purpose: thin Siena port lifecycle layer that binds MDIO-over-MCDI access, PHY probing, and MAC stats setup/teardown.
- Important symbols: `efx_mcdi_mdio_read()`, `efx_mcdi_mdio_write()`, `efx_siena_mcdi_mac_check_fault()`, `efx_siena_mcdi_port_probe()`, `efx_siena_mcdi_port_remove()`.
- Dependencies: `efx_siena_mcdi_rpc()` for firmware RPCs, `netdev_priv()` to recover `struct efx_nic`, and helpers from `mcdi_port_common.c` for PHY/stat handling.
- Integration role: `port_probe()` seeds `efx->mdio` callbacks and capability flags, then delegates to PHY probe and MAC stats allocation; `port_remove()` unwinds those pieces in reverse.
- Risks/study notes: MDIO helpers only validate returned MCDI status, not `outlen`; `mac_check_fault()` treats RPC failure as fault-present; probe initializes `mdio.mode_support` before `efx_siena_mcdi_phy_probe()` recalculates it from firmware PHY config.
