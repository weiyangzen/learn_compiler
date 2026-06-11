# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dvo_dev.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dvo_dev.h`
Defines the driver-side abstraction for external DVO chips: `struct intel_dvo_device` plus `struct intel_dvo_dev_ops`. The ops cover init, DPMS, mode validation/programming, detect, hardware-state query, destroy, and debug dump; this is the contract the generic DVO encoder uses, so studying individual chip backends would be the next step.
