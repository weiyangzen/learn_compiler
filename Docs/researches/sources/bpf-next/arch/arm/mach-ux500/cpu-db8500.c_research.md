# Research: sources/bpf-next/arch/arm/mach-ux500/cpu-db8500.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-ux500/cpu-db8500.c`
- Purpose: DB8500 DT machine support including IRQ/PM init, L2 unlock workaround, restart, and OF device population.
- Important symbols: `ux500_l2x0_unlock()` clears PL310 lockdown registers; `ux500_init_irq()` initializes irqchip, PRCMU, PM, and outer-cache secure-write hook; `ux500_restart()` calls `prcmu_system_reset(0)`; `u8500_init_machine()` populates from selected bus nodes.
- Dependencies/integration: depends on PRCMU, L2X0, outer-cache, DT resources, and registers `DT_MACHINE_START(U8500_DT, ...)`.
- Risks/study notes: `ux500_l2c310_write_sec()` is a no-op, documenting lack of secure-register access; PRCMU resource lookup failure disables PM setup.
