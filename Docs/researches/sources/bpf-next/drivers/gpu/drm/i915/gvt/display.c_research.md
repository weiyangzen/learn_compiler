# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/display.c

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/display.c`
- Purpose: emulates a virtual display/monitor for vGPU guests, including EDID/DPCD presentation, platform-specific display register state, hotplug events, and vblank timers.
- Important symbols/config: hardcoded EDID tables for `1024x768` and `1920x1200`; fixed DP 1.2-style DPCD header; `setup_virtual_dp_monitor()`, `emulate_monitor_status_change()`, `vgpu_update_vblank_emulation()`, `intel_vgpu_emulate_vblank()`, `intel_vgpu_emulate_hotplug()`, `intel_vgpu_init_display()`.
- Dependencies/integration: touches many display registers/macros, `display_helpers.h`, hrtimers, virtual IRQ/event injection, and per-port vGPU display state. It is the guest-facing display model for GVT.
- Risks/study notes: register programming is heavily platform-special-cased and assumes a narrow virtual topology (notably comments about one enabled pipe/transcoder); timing is derived from a fixed refresh rate unless guest updates it; cleanup/init choose only one default virtual DP port depending on platform.
