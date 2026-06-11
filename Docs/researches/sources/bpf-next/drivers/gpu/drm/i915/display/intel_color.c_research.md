# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_color.c

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_color.c`
- Purpose: central i915 display color-management implementation across generations, covering atomic validation, LUT/CSC assignment, MMIO/DSB programming, readback, equality checks, and plane-level HDR/3D LUT programming.
- Important symbols/configuration: `struct intel_color_funcs` is the per-platform vtable; `*_color_check()`, `*_assign_luts()`, `*_assign_csc()`, `*_load_luts()`, `*_read_luts()`, and `*_lut_equal()` encode the generation split. Fixed-point conversion helpers like `ctm_to_twos_complement()`, `ILK_CSC_COEFF_FP`, and `create_resized_lut()` are the core data-shaping utilities.
- Dependencies/integration: tightly coupled to `intel_crtc_state`, `intel_plane_state`, DRM color blobs/CTM/LUT helpers, `intel_de_*` MMIO accessors, DSB submission (`intel_dsb_*`), VRR/PSR workarounds, and display-version/platform feature gates such as `DISPLAY_VER()`, `HAS_GMCH()`, `HAS_DOUBLE_BUFFERED_LUT()`.
- Risks/study notes: this file carries many hardware workarounds and generation-specific invariants, so behavior is easy to regress when moving logic between hooks. Readback is intentionally incomplete for some modes (`ICL` multi-segment gamma only checks the superfine segment). The Xe_LPD HDR plane LUT code is visibly unfinished (`TODO` comments), and `xelpd_program_plane_pre_csc_lut()` has a suspicious `while (i++ > 130)` clamp loop that deserves scrutiny.
