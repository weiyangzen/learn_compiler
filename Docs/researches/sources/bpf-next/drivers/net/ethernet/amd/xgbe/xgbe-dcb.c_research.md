# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-dcb.c

Source group: `group-002388-0b655c36c64b`
Grouped report: `Docs/researches/groups/group-002388-0b655c36c64b_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-dcb.c`
- Purpose: DCBNL glue for IEEE ETS/PFC configuration and DCBX capability exposure.
- Important symbols/config:
  - ETS handlers: `xgbe_dcb_ieee_getets`, `xgbe_dcb_ieee_setets`.
  - PFC handlers: `xgbe_dcb_ieee_getpfc`, `xgbe_dcb_ieee_setpfc`.
  - DCBX mode: `xgbe_dcb_getdcbx`, `xgbe_dcb_setdcbx`.
  - Exported ops table: `xgbe_dcbnl_ops`, returned by `xgbe_get_dcbnl_ops`.
- Dependencies:
  - Linux DCB userspace API types from `net/dcbnl.h`.
  - Driver state in `struct xgbe_prv_data`: `hw_feat.tc_cnt`, cached `ets`/`pfc`, `num_tcs`, and hardware callbacks `config_dcb_tc` / `config_dcb_pfc`.
- Integration role:
  - Validates user-supplied DCB state, persists it in `pdata`, then asks hardware-facing code in `xgbe-dev.c` to reprogram queues/fifos/flow control.
- Risks:
  - ETS only accepts `STRICT` and `ETS`; any other TSA is rejected.
  - ETS weights must sum to 100 if any TC uses ETS.
  - PFC enable mask is bounded by reported traffic-class count; bad masks are rejected early.
- Study notes:
  - This file is policy/validation only; actual register programming lives in hardware callbacks.
  - `devm_kzalloc` makes ETS/PFC lifetime match the device, not the specific netdev configuration session.
