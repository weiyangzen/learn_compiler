# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display.h

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display.h`
- Purpose: umbrella display header for i915 display code. It names core enums/objects, supplies iteration macros, lightweight helpers, and declares a large cross-module API for modesetting, transcoders, PHY/port mapping, M/N link math, power domains, and atomic state handling.
- Important symbols/configuration: `pipe_name()`, `transcoder_name()`, `port_identifier()`, `transcoder_is_dsi()`, `enum tc_port`, `enum phy`, `enum phy_fia`; many `for_each_*` macros over pipes/transcoders/planes/connectors/CRTCs/encoders and atomic state objects; `INTEL_DISPLAY_STATE_WARN()` centralizes noisy state-check reporting behind `verbose_state_checks`.
- Dependencies: pulls in DRM core types plus `i915_reg_defs.h` and `intel_display_limits.h`; most prototypes depend on `intel_crtc_state`, `intel_atomic_state`, `intel_display`, encoder/plane types, and register types like `i915_reg_t`.
- Integration role: this is the shared contract between display submodules. Iteration macros encode common traversal patterns, and function declarations expose the top-level display pipeline operations used by driver bring-up, atomic commits, validation, and hardware programming.
- Risks: many macros evaluate arguments repeatedly and assume stable enum/layout contracts; pipe/transcoder ordering assumptions are important; helper names still straddle legacy aliases (`TRANSCODER_DSI_A/C` vs `TRANSCODER_DSI_0/1`).
- Study notes: read alongside `intel_display_limits.h` and `intel_display_device.h` first, then use the prototype groups here to map which `.c` files own validation, modeset, encoder, and interrupt logic.
