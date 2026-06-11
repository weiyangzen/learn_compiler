# Research: sources/bpf-next/drivers/i2c/busses/i2c-acorn.c

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-acorn.c`
Purpose: very small platform-specific Acorn IOC/IOMD driver that exposes the machine’s I2C lines through the generic bit-banging algorithm. It preserves unrelated IOC control bits while toggling SCL/SDA.

Important symbols: `force_ones`, `ioc_setscl()`, `ioc_setsda()`, `ioc_getscl()`, `ioc_getsda()`, static `i2c_algo_bit_data ioc_data`, and adapter `ioc_ops`. Dependencies: Acorn IOC register accessors (`ioc_readb/ioc_writeb`) and `i2c_bit_add_numbered_bus()`. Integration role: example of a thin hardware wrapper around `i2c-algo-bit`. Risks/study notes: global `force_ones` mirrors output state because readback may not reflect driven values; there is no explicit remove path since this is init-time static registration.
