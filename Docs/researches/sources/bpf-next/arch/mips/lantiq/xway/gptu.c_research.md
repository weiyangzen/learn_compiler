# Research: sources/bpf-next/arch/mips/lantiq/xway/gptu.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/xway/gptu.c`
Purpose: GPTU timer block init plus clkdev wrappers that expose six timer channels as pseudo-clocks.

Important symbols/configuration: timer register layout macros; `gptu_enable/gptu_disable` request/free per-timer IRQs and start periodic counting; `clkdev_add_gptu()` registers six named clocks (`timer1a`..`timer3b`); `gptu_probe()` validates six IRQ resources, maps MMIO, enables block clock, checks `GPTU_MAGIC`, and registers clocks.

Dependencies/integration: platform driver matched on `lantiq,gptu-xway`; depends on local `struct clk` abstraction.

Risks: IRQ resource count is hard-coded to 6; driver name variable is misleading (`dma_driver` for GPTU); timers are controlled via clock enable/disable semantics, which is unusual.

Study notes: this is a platform service layer, not a generic Linux timer driver.
