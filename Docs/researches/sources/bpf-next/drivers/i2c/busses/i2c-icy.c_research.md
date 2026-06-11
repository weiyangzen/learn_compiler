# Research: sources/bpf-next/drivers/i2c/busses/i2c-icy.c

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-icy.c`
- Purpose: Zorro-bus driver for a PCF8584-compatible ICY I2C card on Amiga systems, implemented via the common `i2c-algo-pcf` framework.
- Key symbols: `struct icy_i2c` stores the adapter, S0/S1 register addresses, and an optional auto-created `ltc2990` client; callback set `icy_pcf_setpcf/getpcf/getown/getclock/waitforpin` supplies the low-level PCF8584 operations.
- Flow/dependencies: probe allocates adapter/algo data, reserves 4 bytes of Zorro memory, maps `reg_s0` and `reg_s1`, registers the bus with `i2c_pcf_add_bus()`, then scans known LTC2990 addresses and creates a client with software-node properties for board-specific measurement modes.
- Risks/study notes: IRQ support is intentionally absent because Zorro level-triggered IRQs conflict with `i2c-algo-pcf` expectations; this file mixes bus bring-up with board-sensor instantiation, so the LTC2990 software-node/property block is part of visible integration behavior.
