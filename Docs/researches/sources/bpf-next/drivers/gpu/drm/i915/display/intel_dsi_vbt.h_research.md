# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_vbt.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_vbt.h`
Public header for VBT-driven DSI setup and sequence execution. The interface is intentionally small: initialize fields, initialize helper GPIOs, execute named sequence blocks, and log parameters; the interesting behavior is all in the parser/executor implementation.
