# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_display.c

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_display.c`
- Purpose: PCH transcoder/FDI-side enable, disable, readout, and sanitization logic for split-PCH platforms.
- Important symbols: `ilk_pch_*()` enable/disable/get_config paths, `lpt_pch_*()` paths, `intel_pch_sanitize()`, M/N helpers, assertions for disabled ports/transcoder state, IBX port-sanitize helpers.
- Dependencies: FDI training/control, PCH DPLL selection, port enable detectors for DP/HDMI/CRT/LVDS/SDVO, transcoder/DP control registers, panel power-sequencer unlock assertions.
- Integration role: owns the south-display half of modeset sequencing on Ironlake/CPT/LPT families: training FDI, programming PCH transcoders, handling DP transcoding bits, reading back active state, and cleaning BIOS transcoder-select leftovers.
- Risks: ordering is strict; asserts document hardware requirements (FDI, DPLL, ports off before disable, PPS unlock before timing writes). Readout and sanitize paths depend on register fields that differ by PCH generation.
- Study notes: two families exist here: ILK/CPT with per-pipe PCH transcoders, and LPT with a single PCH transcoder on `PIPE_A`.
