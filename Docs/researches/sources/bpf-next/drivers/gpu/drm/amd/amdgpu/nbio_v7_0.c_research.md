# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`
- Purpose: NBIO v7.0 backend adding SYSHUB indirect clock-gating control on top of standard doorbell/HDP/IH/remap operations.
- Important symbols: `nbio_v7_0_funcs`, `nbio_v7_0_hdp_flush_reg`; `nbio_7_0_read_syshub_ind_mmr()`/`write_syshub_ind_mmr()` are the distinctive pieces; selfring doorbell aperture helper is empty.
- Dependencies/integration: relies on generated `nbio_7_0_*` and `vega10_enum.h`, KFD constants, and sideband PCIE accessors; higher layers depend on the function table for all NBIO interactions.
- Risks/study notes: `get_clockgating_state()` checks `smnCPM_CONTROL` while enabling MGCG via `smnNBIF_MGCG_CTRL_LCLK` plus SYSHUB registers, so reported state may not fully reflect what `update_medium_grain_clock_gating()` changes; selfring aperture support is absent.
