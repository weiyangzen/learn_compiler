# Research: sources/bpf-next/arch/arm/mach-sa1100/clock.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/clock.c`
- Purpose: initializes core SA11x0 clocks using common clk framework: fixed 32.768 kHz and 3.6864 MHz roots, computed MPLL, TUCR mux, and GPIO27 output clock for SA1111.
- Dependencies/integration: uses direct SA1100 register access (`GAFR`, `GPDR`, `TUCR`) and registers clkdev aliases for RTC, framebuffer, PCMCIA, SA1111, etc. Risks: enable/disable paths manipulate global pin mux under local IRQ disable, and rate calculation trusts `sa11x0_getspeed()`/`PPCR`.
