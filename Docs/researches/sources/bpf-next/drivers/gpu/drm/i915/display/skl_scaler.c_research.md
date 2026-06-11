# Research: sources/bpf-next/drivers/gpu/drm/i915/display/skl_scaler.c

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_scaler.c`
- Purpose: manages scaler requirement staging, validation, allocation, hardware programming, detachment, state readout, CASF interaction, and scaler-related prefill estimates.
- Important symbols/configuration: `skl_update_scaler_crtc()`, `skl_update_scaler_plane()`, `intel_atomic_setup_scalers()`, `skl_pfit_enable()`, `skl_program_plane_scaler()`, `skl_detach_scalers()`, `skl_scaler_get_config()`, `skl_scaler_mode_valid()`, plus prefill helpers and scaling limit helpers. `skl_scaler_calc_phase()` encodes the key phase math.
- Dependencies: uses DRM rect scaling math, framebuffer format helpers, display WA hooks, CASF support, DSB/MMIO register programming, and plane/crtc state tracking. Generation-specific behavior is pervasive.
- Integration role: central scaler allocator/programmer in the atomic pipeline. It converts staged “needs scaler” marks into concrete scaler IDs/modes, then programs either plane scalers or pipe/pfit scalers during commit.
- Risks: multiple TODO/FIXME notes show incomplete modeling: HQ-vs-dynamic mode selection, exact downscale limits, prefill adjustments based on actual assigned scaler factors, and interlace restrictions. Allocation must also avoid conflicting with CASF’s need for scaler 1.
- Study notes: read in phases: requirement staging (`skl_update_scaler*`) -> assignment (`intel_atomic_setup_scalers`) -> programming (`skl_program_plane_scaler`, `skl_pfit_enable`) -> teardown/readback. The distinction between staged state and actual register updates is important.
