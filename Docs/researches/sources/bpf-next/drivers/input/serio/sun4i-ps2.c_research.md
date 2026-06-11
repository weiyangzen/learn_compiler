# Research: sources/bpf-next/drivers/input/serio/sun4i-ps2.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/serio/sun4i-ps2.c`
- Purpose: platform `serio` host driver for the Allwinner A10/sun4i PS/2 controller.
- Important symbols/config: register map/bit definitions for PS/2 global, line, FIFO, and clock registers; `struct sun4i_ps2data` owns MMIO base, clock, IRQ, spinlock, and embedded serio; `sun4i_ps2_open/close/write/interrupt` implement the serio transport.
- Dependencies/integration: platform driver matched by OF compatible `allwinner,sun4i-a10-ps2`; depends on clk API, IRQ API, MMIO, and serio core registration.
- Risks/study notes: error mapping in IRQ path is coarse (`SERIO_FRAME`, `SERIO_PARITY`, `SERIO_TIMEOUT` flags are derived from status bits); probe uses manual `ioremap`/`clk_get`/`request_irq` rather than devm cleanup; transmit waits up to 10 seconds polling FIFO-ready, so write latency can be large on broken hardware.
