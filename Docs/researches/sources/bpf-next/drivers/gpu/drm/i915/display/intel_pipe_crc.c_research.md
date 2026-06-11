# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pipe_crc.c

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pipe_crc.c`
- Purpose: pipe CRC source selection, validation, enable/disable, and workarounds for debugfs CRC capture across many Intel display generations.
- Important symbols: `pipe_crc_sources[]`, per-generation `*_pipe_crc_ctl_reg()` builders, `intel_crtc_set_crc_source()`, `intel_crtc_verify_crc_source()`, `intel_crtc_enable_pipe_crc()`, `intel_crtc_disable_pipe_crc()`, `intel_crtc_crc_setup_workarounds()`.
- Dependencies: DRM CRC framework, MMIO CRC control registers, IRQ synchronization, power-domain get/put, atomic commits for PSR/workaround toggling, encoder inspection for AUTO source.
- Integration role: user-facing debug/test facility. It validates source names, powers the pipe, installs required workarounds, programs the hardware CRC tap point, and tears it down cleanly.
- Risks: source availability varies sharply by generation; some sources are deliberately rejected due to broken hardware behavior (g4x DP CRC); enabling CRC can force internal modeset changes via atomic commit; valleyview/cherryview need symbol-stability tweaks and reset undo paths.
- Study notes: the main design split is “string/API handling” versus “per-generation register encoding.” AUTO source is resolved by inspecting attached encoders, not by hardware default behavior.
