# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_tv.c

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tv.c`
- Purpose: legacy integrated TV-out support for older Intel chipsets, covering connector detection, TV mode synthesis, scaling/margins, and hardware programming for composite, S-video, and component outputs.
- Important symbols: large static data tables (`filter_table`, `tv_modes`, color conversion and level tables), `struct tv_mode`, `struct intel_tv_connector_state`, mode conversion/scaling helpers, detection helpers (`intel_tv_detect_type()`), config path (`intel_tv_compute_config()` / `intel_tv_get_config()`), and enable path (`intel_tv_pre_enable()`, `intel_enable_tv()`, `intel_disable_tv()`).
- Configuration logic: TV formats are table-driven, including oversampling, interlace/progressive flags, subcarrier DDA parameters, burst timing, margins, and color-conversion constants. Modes exposed to userspace are synthesized by scaling TV timings to common input resolutions.
- Dependencies: DRM connector/encoder helpers, EDID/probe infrastructure, i915 load-detect path, DPLL clock computation, display IRQ helpers, TV-specific MMIO register definitions, and BIOS presence detection.
- Integration role: encapsulates an entire legacy output pipeline, from probing physical connector type via DAC sense to programming timing/filter/CSC/window registers before enabling the TV encoder.
- Risks: many hard-coded “magic number” tables and analog-TV-specific timing assumptions; detection temporarily reprograms hardware and disables TV interrupts; gen3 has special width/scaling constraints; several paths depend on maintaining plausible vblank behavior even though TV encoder timing stalls the pipe in nonstandard ways.
- Study notes: the main conceptual split is between static standards data (`tv_modes` and CSC/levels tables) and runtime adaptation (`intel_tv_compute_config()` plus margin/scaling helpers). The long comment in `intel_tv_compute_config()` is important because it explains why pipe timings and scanline behavior are only approximate under TV output.
