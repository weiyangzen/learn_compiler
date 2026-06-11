# Research: sources/bpf-next/drivers/irqchip/irq-gic-common.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-common.c`
- Purpose: shared helper code for ARM GIC implementations, covering quirk enablement, trigger configuration, and distributor/CPU interface bulk initialization.
- Important symbols: `struct gic_quirk` consumers drive `gic_enable_of_quirks()` and `gic_enable_quirks()`; `irq_controller_lock` serializes shared config register writes.
- Core helpers: `gic_configure_irq()` rewrites the 2-bit trigger field for one interrupt and verifies the write stuck; `gic_dist_config()` initializes SPIs to active-low level and default priority, then deactivates/disables them; `gic_cpu_config()` does the same for SGIs/PPIs.
- Integration role: these routines are support infrastructure used by larger GIC drivers rather than a standalone controller.
- Risks/study notes: failed writeback is treated as non-fatal for some cases by caller policy, but the helper just returns `-EINVAL`; quirk enablement only logs when the quirk callback returns true.
