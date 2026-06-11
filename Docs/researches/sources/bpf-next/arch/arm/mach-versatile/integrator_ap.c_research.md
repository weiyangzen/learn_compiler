# Research: sources/bpf-next/arch/arm/mach-versatile/integrator_ap.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/integrator_ap.c`
- Purpose: Integrator/AP DT machine support with static mappings, IRQ syscore save/restore, PL010 modem-control callback, and OF population auxdata.
- Important symbols: `ap_io_desc`, `irq_syscore_ops`, `integrator_uart_set_mctrl()`, `ap_uart_data`, `ap_auxdata_lookup`, and `DT_MACHINE_START(INTEGRATOR_AP_DT, ...)`.
- Dependencies/integration: relies on regmap access to AP syscon, common `cm_init()`, and DT population of PrimeCell UARTs with platform callbacks.
- Risks/study notes: modem-control writes split across CTRLS/CTRLC and only log errors; PM syscore path manually snapshots/restores IRQ enable state.
