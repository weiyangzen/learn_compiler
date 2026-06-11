# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_link_bw.c

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_link_bw.c`
Purpose: shared display-link bandwidth limit management across atomic checks, with per-pipe max-link-bpp tracking and connector debugfs override support. Important symbols: `intel_link_bw_init_limits()`, `intel_link_bw_reduce_bpp()`/`__intel_link_bw_reduce_bpp()` for fallback selection, `intel_link_bw_compute_pipe_bpp()` for clamping pipe bpp, `intel_link_bw_atomic_check()` coordinating MST/tunnel/FDI checks, and debugfs parsing/writing for `intel_force_link_bpp`. Dependencies: atomic state helpers, DP MST/tunneling, FDI checks, DSC helpers, fixed-point Q4 math, connector state iteration, and DRM debugfs/locking. Integration role: central policy object used by multiple link-sharing subsystems to converge on a valid modeset when aggregate bandwidth is overcommitted. Risks/study notes: forced BPP is connector-scoped and may be broken only on second pass; DSC state may only increase (`link_dsc_pipes` invariant); several comments call out known approximation gaps, especially YUV420 vs actual link bpp.
