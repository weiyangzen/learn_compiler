# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dvo_regs.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dvo_regs.h`
Hardware register definitions for DVO port control and source-dimension programming. `DVO(port)` packs enable, pipe select, sync polarity, data order, and stall controls; `DVO_SRCDIM(port)` programs input dimensions. This is low-level ABI material for the legacy DVO path and should be read with `intel_dvo_pre_enable()`.
