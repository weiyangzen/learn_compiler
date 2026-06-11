# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_dcb_nl.c

Source group: `group-002487-5231410be7ef`
Grouped report: `Docs/researches/groups/group-002487-5231410be7ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_dcb_nl.c`
- Purpose: Linux DCBNL bridge for i40e, exposing IEEE/CEE DCB configuration to userspace and syncing changes into `pf->hw.local_dcbx_config` via `i40e_hw_dcb_config`.
- Important symbols: IEEE ops (`i40e_dcbnl_ieee_getets/getpfc/setets/setpfc/setapp/delapp`), CEE callbacks (`set/get_pg_*`, `set/get_pfc_cfg`, `setall`), capability/mode handlers (`i40e_dcbnl_get_cap`, `i40e_dcbnl_setdcbx`), and app-table utilities (`i40e_dcbnl_set_all`, `i40e_dcbnl_flush_apps`, `i40e_dcbnl_find_app`).
- Dependencies/integration: compiled only under `CONFIG_I40E_DCB`; depends on kernel `dcbnl.h`, user-visible `dcb_ieee_setapp/delapp`, PF/VSI state from `i40e.h`, and the lower-level DCB core in `i40e_dcb.c`.
- Risks/study notes: almost every mutator is gated by `DCB_CAP_DCBX_VER_*` and rejects firmware-managed LLDP (`DCB_CAP_DCBX_LLD_MANAGED`), so DCB mode/state transitions are central to behavior. `ieee_delapp` preserves app slot 0 because firmware requires at least one app; that implicit reservation matters when debugging “cannot delete” behavior.
