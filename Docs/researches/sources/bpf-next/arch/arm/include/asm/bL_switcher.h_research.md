# Research: sources/bpf-next/arch/arm/include/asm/bL_switcher.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/bL_switcher.h`
Purpose: interface for big.LITTLE cluster switching support. Important symbols are `bL_switch_request_cb`, the convenience wrapper `bL_switch_request`, notifier event IDs `BL_NOTIFY_*`, and the `CONFIG_BL_SWITCHER`-gated notifier/enable-state APIs. Dependencies are kernel notifier infrastructure and ARM MPIDR/logical-index users; this header lets platform/runtime code coordinate switcher state and trace triggering. Risks/study: the stubbed-out `#else` branch silently returns benign values when the feature is off, so call sites must not assume switching exists.
