# Research: sources/bpf-next/arch/arm/mach-rockchip/platsmp.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rockchip/platsmp.c`
Implements Rockchip SMP prepare/boot/hotplug: discovers SRAM/PMU/SCU from DT, powers domains on/off via regmap and reset controls, populates SRAM trampoline/mailbox, and registers CPU enable-method handlers (`rk3036-smp`, `rk3066-smp`). Key dependencies are DT memory mappings, reset controls, SCU helpers, cache flushes, and ARM CPU part detection; risks include busy-wait power-domain polling with no timeout, dependence on boot ROM mailbox conventions, and divergent Cortex-A9 vs non-A9 flows.
