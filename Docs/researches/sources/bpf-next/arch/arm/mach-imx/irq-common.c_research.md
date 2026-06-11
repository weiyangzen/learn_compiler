# Research: sources/bpf-next/arch/arm/mach-imx/irq-common.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/irq-common.c`
- Purpose: shared helper to route a Linux IRQ to FIQ-capable controller-specific backends.
- Important symbols: `mxc_set_irq_fiq()`, `struct mxc_extra_irq` usage via generic-chip `private`.
- Dependencies/integration/risk: only works for controllers that populate `gc->private`; returns `-ENOSYS` otherwise, so callers must tolerate unsupported paths.
