# Research: sources/bpf-next/arch/arm/mach-footbridge/netwinder-hw.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/netwinder-hw.c`
- Purpose: NetWinder board hardware bring-up: SuperIO/GPIO/CPLD programming, sound/gameport init, restart path, and optional LEDs.
- Important symbols: Winbond helper family `wb977_*`, exported GPIO/CPLD APIs `nw_gpio_modify_*`, `nw_cpld_modify()`, `rwa010_*` audio init, `netwinder_restart()`, `MACHINE_START(NETWINDER, ...)`.
- Dependencies/integration/risk: extensive direct port programming with timing delays and magic sequences; extremely board-specific and fragile, especially the SuperIO/CPLD/audio init order and shared `nw_gpio_lock`.
