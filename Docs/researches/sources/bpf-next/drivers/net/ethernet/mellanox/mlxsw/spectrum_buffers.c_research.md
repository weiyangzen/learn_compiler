# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_buffers.c

Source group: `group-002581-e5f65bb419ce`
Grouped report: `Docs/researches/groups/group-002581-e5f65bb419ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_buffers.c`
- Purpose: shared-buffer and headroom management for Spectrum ports. It programs HW buffer registers (`SBPR`, `SBCM`, `SBPM`, `SBMM`, `PBMC`, `PPTB`, `SBIB`, `SBSR`) and exposes devlink shared-buffer control/occupancy hooks.
- Important state:
  - `mlxsw_sp_sb` holds global buffer geometry: `cell_size`, `sb_size`, `max_headroom_cells`, per-port state, and pool records.
  - `mlxsw_sp_sb_vals` is the chip-generation config bundle: pool descriptors, default pool/class mappings, multicast mappings, and per-generation defaults.
  - `mlxsw_sp_sb_ops` provides generation-specific internal buffer sizing (`mlxsw_sp1/2/3_sb_ops`).
  - `mlxsw_sp_hdroom_*()` functions maintain per-port headroom state and safely reprogram PB/priority/int-buffer state.
- Configuration model:
  - Pool defaults are table-driven (`mlxsw_sp1_sb_prs`, `mlxsw_sp2_sb_prs`, `*_cms_*`, `*_pms`, `mlxsw_sp_sb_mms`).
  - Special size sentinels `MLXSW_SP_SB_INFI` and `MLXSW_SP_SB_REST` mean “infinite” and “consume remaining cells in this direction”.
  - Dynamic thresholds are converted to/from devlink values by `mlxsw_sp_sb_threshold_in/out()` with the alpha offset macro.
- Integration role:
  - `mlxsw_sp_buffers_init()` validates firmware resources, allocates software mirrors, pushes pool/class defaults, initializes CPU-port state, and registers the devlink SB instance.
  - `mlxsw_sp_port_buffers_init()` allocates per-port headroom state, configures default headroom, then programs per-port class mappings and pool thresholds.
  - DCB and ethtool PAUSE/PFC code depend on `mlxsw_sp_hdroom_*()` and `mlxsw_sp_hdroom_configure()`.
- Dependencies: heavy coupling to `reg.h` pack/unpack helpers, `mlxsw_reg_write/query/trans_*`, devlink SB APIs, and `spectrum.h` port/core structures.
- Risks / study notes:
  - Many defaults differ between Spectrum-1 and Spectrum-2; table order must stay aligned with `pool_dess`.
  - Reconfiguration is carefully staged in `__mlxsw_sp_hdroom_configure()` to avoid transient drops; rollback paths matter.
  - CPU port is special-cased repeatedly because ingress quotas/occupancy are unsupported there.
  - Occupancy snapshot/clear batching uses `SBSR` paging and bulk transactions; off-by-one/page accounting bugs here would be hard to diagnose.
