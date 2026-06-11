# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_nl.c

Source group: `group-002519-392f030aeeff`
Grouped report: `Docs/researches/groups/group-002519-392f030aeeff_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_nl.c`
- Purpose: DCB netlink control plane for ixgbe, supporting both legacy CEE-style callbacks and IEEE 802.1Qaz ETS/PFC/app configuration through `dcbnl_rtnl_ops`.
- Important symbols/configuration: change bitmap flags `BIT_PFC`, `BIT_PG_RX`, `BIT_PG_TX`, `BIT_APP_UPCHG`; `ixgbe_copy_dcb_cfg`; state and capability callbacks; CEE path `ixgbe_dcbnl_set_all`; IEEE path `ixgbe_dcbnl_ieee_setets`, `ixgbe_dcbnl_ieee_setpfc`, `ixgbe_dcbnl_ieee_setapp`, `ixgbe_dcbnl_ieee_delapp`; published ops table `ixgbe_dcbnl_ops`.
- Dependencies: `struct ixgbe_adapter`, `ixgbe_setup_tc`, generic DCB helpers from `ixgbe_dcb.c`, per-generation hardware programming, Linux DCB core helpers like `dcb_getapp`, `dcb_ieee_setapp`, `dcb_ieee_getapp_mask`, plus optional FCoE and SR-IOV hooks visible through macros/includes.
- Integration role: bridges userspace DCB management into the driver’s runtime config, hardware reprogramming, and sometimes full device reset/reopen flows.
- Risks: many setters mutate `temp_dcb_cfg` first and rely on `setall`/IEEE apply paths later; partial configuration state is expected. `ixgbe_dcbnl_devreset` stops and reopens the netdev while holding a reset bit, so callers must tolerate disruptive reconfiguration. Several paths assume `adapter->ixgbe_ieee_ets` exists before PFC/apply operations.
- Study notes: separate the two modes: CEE uses `temp_dcb_cfg` plus `setall`, IEEE uses cached `ieee_ets`/`ieee_pfc` structs and applies immediately. The `dcbx_cap` mode gate is the first branch to inspect for behavior.
