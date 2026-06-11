# Research: sources/bpf-next/drivers/i2c/busses/i2c-rcar.c

Source group: `group-001914-c8ead56650f4`
Grouped report: `Docs/researches/groups/group-001914-c8ead56650f4_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-rcar.c`
- Purpose/integration: Renesas R-Car platform I2C master/slave driver registered as a numbered `platform_driver`; supports Gen1-Gen4 variants, bus recovery, optional Host Notify slave device, runtime PM, and per-transfer reset on Gen3+.
- Important symbols/config: `struct rcar_i2c_priv` centralizes adapter/DMA/reset/slave state; transfer flow is `rcar_i2c_first_msg()` -> `rcar_i2c_prepare_msg()` -> `rcar_i2c_irq_send()/recv()`; clocking splits between legacy `ICCCR` programming and Gen3+ `ICCCR2/ICMPR/ICHPR/ICLPR/ICFBSCR`; DT `compatible`, `multi-master`, and `smbus` flags alter PM and functionality.
- Risks/study notes: driver is explicitly lock-free in IRQ context because Gen2 hardware races on phase changes; DMA is constrained (`RCAR_MIN_DMA_LEN`, RXDMA forbidden after one RX on Gen3+ via `ID_P_NO_RXDMA`); study `flags` lifecycle (`ID_*`) and the different Gen2 vs Gen3 IRQ entry ordering, because START/STOP clearing order is hardware-sensitive.
