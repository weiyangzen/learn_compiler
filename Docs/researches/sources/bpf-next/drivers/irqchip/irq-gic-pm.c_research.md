# Research: sources/bpf-next/drivers/irqchip/irq-gic-pm.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-pm.c`
- Purpose: runtime-PM wrapper for a child GIC instance, used here for NVIDIA Tegra210 AGIC.
- Important symbols: `gic_chip_pm` bundles restored `gic_chip_data`, required clocks, and PM callbacks; `gic400_data` defines the single `"clk"` dependency.
- Core flow: runtime resume enables clocks and, after the first initialization pass, restores distributor and CPU interface state with `gic_dist_restore()` and `gic_cpu_restore()`. Suspend saves state then disables clocks.
- Probe path: parses parent IRQ, acquires clocks, runtime-resumes the device, calls `gic_of_init_child()` to build the actual GIC, then drops the runtime PM ref.
- Integration: implemented as a builtin platform driver matched on `"nvidia,tegra210-agic"`; system sleep delegates to runtime PM force suspend/resume.
- Risks/study notes: the first resume intentionally skips restore because `chip_data` is still `NULL`; error unwinding disposes the parent IRQ mapping manually.
