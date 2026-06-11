# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi.h`
Defines `struct intel_dsi` and `struct intel_dsi_host`, the main per-encoder state for DSI panels. Important configuration fields include lane count, mode type, dual-link mode, pixel format, VBT-derived timings/delays, GPIO handles, and per-port host/device pointers; this is the shared state container used by VBT parsing, backlight, and transport code, so field semantics are worth mapping carefully before tracing enable sequences.
