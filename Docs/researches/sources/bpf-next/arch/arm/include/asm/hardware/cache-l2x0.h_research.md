# Research: sources/bpf-next/arch/arm/include/asm/hardware/cache-l2x0.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hardware/cache-l2x0.h`
Purpose: register definitions and API for ARM L2X0/L210/L220/L310 controllers. Important symbols include register offsets, cache ID/RTL constants, many AUX/prefetch/power-control bitfields, PMU hooks, `l2x0_init()`/`l2x0_of_init()`, and saved-state struct `l2x0_regs`. Depends on MMIO types, OF/PMU config, and init code; this is the main L2 cache-controller ABI for many ARM SoCs. Risks/study: many bit definitions are RTL- and controller-version-specific, so driver code must gate features carefully.
