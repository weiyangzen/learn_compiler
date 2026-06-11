# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_0.c

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_0.c`
- Purpose: JPEG v5.0.0 support with DPG-aware startup and reuse of v4.0.3 ring packet emit helpers.
- Important symbols: `jpeg_v5_0_0_start/stop`, `jpeg_v5_0_0_start_dpg_mode`, `jpeg_engine_5_0_0_dpg_clock_gating_mode`, `jpeg_v5_0_0_ring_reset`, `jpeg_v5_0_0_dec_ring_vm_funcs`, and `jpeg_v5_0_0_ip_block`.
- Configuration: one instance/one ring, doorbell-backed; if `AMD_PG_SUPPORT_JPEG_DPG` is set, startup uses SRAM programming and ring test is skipped; `emit_frame_size` is slightly larger than older versions because it reuses v4.0.3 fence helpers.
- Dependencies/integration: generic JPEG helper stack, SOC15 plus SOC24 DPG write helpers/macros, VCN 5.0 IRQ IDs, and v4.0.3 ring packet emission functions for IB/fence/VM flush/start/end.
- Risks: DPG path calls `jpeg_v5_0_0_enable_power_gating()` before enabling PG mode, so naming is counterintuitive and worth tracing carefully; no poison/RAS handling is visible here; block-wide reset still fully restarts JPEG.
- Study notes: this file is mostly a power-management update over prior single-ring generations, not a new ring protocol.
