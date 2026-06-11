# Research: sources/bpf-next/arch/arm/mach-sa1100/ssp.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/ssp.c`
Generic PIO SSP support for SA11x0: interrupt handler, FIFO polling read/write/flush, enable/disable, save/restore state, and resource acquisition via `request_mem_region()` plus `request_irq()`. It is the shared backend consumed by board code like Jornada SSP; main risks are busy-wait timeouts, no locking inside helpers, and the hardware-availability check coupling SSP vs MCP pin mux state.
