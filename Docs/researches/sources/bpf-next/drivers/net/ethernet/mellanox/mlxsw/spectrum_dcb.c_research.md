# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_dcb.c

Source group: `group-002581-e5f65bb419ce`
Grouped report: `Docs/researches/groups/group-002581-e5f65bb419ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_dcb.c`
- Purpose: DCBNL implementation for ETS, APP/DSCP trust, max-rate, PFC, and buffer programming on Spectrum ports.
- Important flows:
  - ETS: `mlxsw_sp_dcbnl_ieee_setets()` validates the user model, programs egress scheduling via `mlxsw_sp_port_ets_set()`, updates prio→TC mapping, then reconfigures ingress headroom based on the new buffer mapping.
  - APP: `mlxsw_sp_port_dcb_app_update()` derives default priority and DSCP/prio maps, programs QPDP/QPDPM/QPDSM, and toggles trust state through QPTS/QRWE.
  - PFC: `mlxsw_sp_dcbnl_ieee_setpfc()` updates headroom losslessness/delay first, then writes PFCC; rollback restores old headroom on failure.
  - Buffer API: `dcbnl_getbuffer/setbuffer` exposes/updates software headroom state when the port is in `MLXSW_SP_HDROOM_MODE_TC`.
- Important state:
  - Uses `mlxsw_sp_port->dcb.{ets,maxrate,pfc,trust_state}`.
  - Reuses `struct mlxsw_sp_hdroom` and buffer helpers from `spectrum_buffers.c`.
- Integration role:
  - Bridges Linux DCBNL operations to Spectrum registers and buffer/headroom programming.
  - `mlxsw_sp_port_dcb_init()` allocates per-port DCB objects and attaches `mlxsw_sp_dcbnl_ops` to `net_device`.
- Dependencies: DCBNL helpers (`dcb_ieee_*`), Spectrum register writers, port scheduling helpers, and buffer/headroom routines.
- Risks / study notes:
  - Several paths are multi-step and only partially rollback; the ordering reflects real HW dependencies.
  - APP support is intentionally limited to DSCP and EtherType selector with protocol `0`; unsupported combinations fail early.
  - PAUSE/PFC mutual exclusion is enforced both here and in ethtool code; headroom logic is shared.
