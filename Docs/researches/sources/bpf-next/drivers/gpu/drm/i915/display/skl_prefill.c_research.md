# Research: sources/bpf-next/drivers/gpu/drm/i915/display/skl_prefill.c

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_prefill.c`
- Purpose: computes prefill requirements in fixed-point scanlines for Skylake-style pipelines, combining frame-start delay, translation latency, DSC cost, scaler cost, watermark cost, and CDCLK adjustment.
- Important symbols/configuration: `skl_prefill_init_worst()`, `skl_prefill_init()`, `skl_prefill_min_guardband()`, `skl_prefill_vblank_too_short()`, `skl_prefill_min_cdclk()`. Internal helpers operate in `.16` scanline units.
- Dependencies: pulls in CDCLK helpers, vblank timing, VDSC prefill contribution, scaler prefill contributions, and watermark prefill helpers.
- Integration role: feeds guardband/CDCLK decisions for VRR and possibly other timing-sensitive checks; it is the quantitative bridge between per-block latency models and whole-pipeline vblank budgeting.
- Risks: several contributors are approximations. `prefill.fixed` hardcodes “20 usec for translation walks/etc.” and trusts subordinate helpers for worst-case scaling; any underestimation impacts guardband safety.
- Study notes: understand the accumulation order: DSC -> second scaler adjustment -> second scaler -> first scaler adjustment -> first scaler -> WM0 -> CDCLK adjustment -> fixed latency.
