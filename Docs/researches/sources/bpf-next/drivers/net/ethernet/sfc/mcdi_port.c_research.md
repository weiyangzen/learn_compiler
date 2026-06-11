# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port.c

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port.c`
- Purpose: thin top-level MCDI port helpers. `efx_mcdi_phy_get_caps()` exposes cached PHY capabilities, `efx_mcdi_mac_check_fault()` queries `MC_CMD_GET_LINK`, and probe/remove wire together PHY probing plus MAC stats init/fini.
- Dependencies: relies on `efx_nic`, `efx_mcdi_rpc()`, `efx_mcdi_phy_probe/remove()`, and `efx_mcdi_mac_init_stats()/fini_stats()` from `mcdi_port_common.c`; compile-time `BUILD_BUG_ON()` checks ensure the expected MCDI request sizes.
- Integration/risk/study: this is glue between device lifecycle and the lower PHY/MAC implementation. Notable risk is `efx_mcdi_mac_check_fault()` treating RPC failure as fault-present, which is conservative but can blur transport errors vs real MAC faults.
