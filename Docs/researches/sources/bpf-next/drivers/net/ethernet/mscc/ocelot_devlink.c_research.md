# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_devlink.c

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_devlink.c`
- Purpose: implements devlink shared-buffer support for Ocelot queue resources by mapping hardware watermarks/reservation tables onto devlink SB pools, per-port pools, and per-TC bindings.
- Important symbols/config: dense index macros (`BUF_*`, `REF_*`, `*_Q_RSRV_*`, `*_P_RSRV_*`, `*_PRIO_SHR_*`, `*_COL_SHR_*`) encode the hardware resource table layout; `ocelot_wm_enc/dec/stat` are exported helpers for watermark encoding and occupancy decoding.
- Dependencies/integration: relies on `ocelot_read_gix/ocelot_write_gix`, `QSYS_RES_CFG/QSYS_RES_STAT`, `ocelot->ops->{wm_enc,wm_dec,wm_stat}`, and Linux `devlink_sb_*` callbacks; `ocelot_net.c` wires these through `ocelot_devlink_ops`.
- Behavior: initialization zeroes all reservations, disables per-TC sharing thresholds, then computes DP0 shared thresholds from `ocelot->pool_size`; setters validate total reservations against ingress/egress pool sizes and roll back on error.
- Risks/study notes: `ocelot_sb_pool_get()` assigns `pool_type` opposite to the file’s own “0 ingress / 1 egress” messages, so pool-index semantics deserve verification; loops use `port <= ocelot->num_phys_ports`, which likely includes a CPU/internal port and affects reservation totals; occupancy snapshot is a stub because hardware lacks atomic snapshots.
