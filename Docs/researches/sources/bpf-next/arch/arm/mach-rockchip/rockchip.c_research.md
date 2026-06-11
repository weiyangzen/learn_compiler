# Research: sources/bpf-next/arch/arm/mach-rockchip/rockchip.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rockchip/rockchip.c`
Registers the generic Rockchip DT machine, works around RK3288 timer7 bootloader state before `timer_probe()`, and invokes `rockchip_suspend_init()` at machine init. Dependencies are DT compatibility checks, clock init, architected timer expectations, and the PM module; risk is the early hard-coded timer register poke for RK3288.
