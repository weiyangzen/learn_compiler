# Research: sources/bpf-next/arch/arm/mach-sunxi/sunxi.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-sunxi/sunxi.c`
- Purpose: DT machine registrations and minimal early init/timer setup for multiple Allwinner families.
- Important symbols: several `*_board_dt_compat[]` arrays; `sun6i_timer_init()` initializes OF clocks, optional reset controller, and probes timers; `sun8i_a83t_cntvoff_init()` calls `secure_cntvoff_init()` on SMP builds.
- Dependencies/integration: machine descriptors select the same common timer init for sun6i/sun8i A23/A33/A83T, while others are match-only registrations.
- Risks/study notes: the A83T special case only initializes CNTVOFF when `CONFIG_SMP`; board support remains intentionally thin.
