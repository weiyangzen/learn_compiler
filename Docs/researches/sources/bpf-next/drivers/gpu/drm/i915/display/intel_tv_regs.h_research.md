# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_tv_regs.h

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tv_regs.h`
- Purpose: register definitions and field encodings for the legacy TV encoder block.
- Important symbols: `TV_CTL`, `TV_DAC`, CSC registers, color knob/level registers, horizontal/vertical timing control registers, subcarrier DDA control, window position/size, filter controls, closed-caption registers, and filter coefficient table MMIO ranges.
- Configuration details: documents oversampling selections, analog output routing, PAL burst/trilevel sync flags, load-detect/test modes, CSC coefficient encodings, scaling fields, and DAC sense/status semantics.
- Dependencies: `intel_display_reg_defs.h` MMIO helpers and bit macros.
- Integration role: hardware ABI used by `intel_tv.c` for detection and programming. The source file writes these registers almost one-for-one from `tv_mode` and connector state.
- Risks: several comments note preserved bits and hardware quirks; some registers represent packed analog-domain encodings that are not obvious from field widths alone. Misusing test-mode or DAC override fields would affect detection and output voltage behavior.
- Study notes: this file is easiest to understand after reading `set_tv_mode_timings()`, `set_color_conversion()`, and `intel_tv_detect_type()` in `intel_tv.c`, which show the intended write patterns.
