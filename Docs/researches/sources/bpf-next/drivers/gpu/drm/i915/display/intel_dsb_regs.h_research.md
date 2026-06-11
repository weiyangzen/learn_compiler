# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsb_regs.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsb_regs.h`
Defines the MMIO layout and bitfields for DSB engines (`HEAD`, `TAIL`, `CTRL`, `POLL*`, `STATUS`, `INTERRUPT`, `PMCTRL`, `CHICKEN`, etc.). These macros are ABI-critical to the hardware interface, and several comments capture generation-specific availability plus some suspicious field-name typos (`DSB_MMIO_DEAD_CLOCK_COUNT_MASK` vs `...CLOCKS...`, `DSB_RM_READY_TIMEOUT_VALUE` use); study this file when validating encoder logic or reviewing register programming bugs.
