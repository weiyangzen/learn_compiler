# Research: sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_wm.c

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_wm.c`
- Purpose: implements display FIFO watermark and self-refresh control for pre-SKL i915 display blocks, spanning legacy i8xx/i9xx, G4X, Pineview, Valleyview/Cherryview, and Ironlake/Haswell-style LP watermarks behind one `intel_wm_funcs` dispatch table.
- Important symbols: `intel_watermark_params`, `intel_wm_config`, `cxsr_latency_table`; generic math helpers `intel_wm_method1()`, `intel_wm_method2()`, `intel_calculate_wm()`; platform pipelines such as `g4x_compute_watermarks()`, `vlv_compute_watermarks()`, `ilk_compute_watermarks()`; programming paths `g4x_program_watermarks()`, `vlv_program_watermarks()`, `ilk_program_watermarks()`; init selector `i9xx_wm_init()`.
- Dependencies/config: heavily tied to MMIO register access via `intel_de_{read,write,rmw}`, atomic state helpers from `intel_atomic.h`, framebuffer/plane visibility from plane/crtc state, PUnit access on VLV/CHV, and latency/register definitions from `i9xx_wm_regs.h`. Platform feature flags in `display->platform` drive nearly every branch.
- Integration role: this is the per-platform watermark engine used during atomic check (`compute_watermarks`), pre-vblank programming (`initial_watermarks`), optional post-vblank optimization (`optimize_watermarks`), inherited state readout/sanitize, and explicit CxSR toggling via `intel_set_memory_cxsr()`.
- Risks: lots of hardware-specific invariants and transitional safety rules. Notable hazards are mismatched FIFO partitioning, invalid intermediate watermarks during atomic updates, CxSR/HPLL enable ordering, PUnit DVFS/PM5 timeout handling, and inherited BIOS state that must be “sanitized” without causing underruns.
- Study notes: read by platform slice, not top-to-bottom. The real structure is: generic formulas -> platform raw watermark computation -> validity/invalidation rules -> merge/program order -> HW readout/sanitize -> `intel_wm_funcs` registration.
