# Research: sources/bpf-next/arch/arm/mach-omap2/omap-wakeupgen.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap-wakeupgen.c`
- Purpose: hierarchical IRQ-chip driver for the OMAP WakeupGen block plus save/restore and CPU-hotplug integration.
- Important symbols: `wakeupgen_mask/unmask`, `wakeupgen_irq_set_type()`, domain ops, `irq_save_context()/irq_restore_context()`, SoC-specific save ops, `omap_secure_apis_support()`.
- Dependencies: IRQ domain/chip framework, GIC parent domain, CPU PM notifier chain, SAR RAM layout, secure dispatcher, DT `IRQCHIP_DECLARE`.
- Integration role: sits above the GIC for SPIs, tracks per-IRQ target CPU, saves wake masks across deep idle, and cooperates with hotplug/PM.
- Risks: `irq_target_cpu[]` is initialized but no local affinity remap logic beyond parent helper is visible; OMAP5 save path appears to store `AUX_CORE_BOOT_0` into both AUXCOREBOOT0 and AUXCOREBOOT1 SAR slots, which is worth checking; behavior differs for GP vs secure devices.
- Study notes: sys_nirq lines are polarity-inverted before reaching GIC, and the driver warns if DT uses low/falling types on other IRQs.
