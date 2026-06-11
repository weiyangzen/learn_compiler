# Research: sources/bpf-next/drivers/i2c/busses/i2c-xiic.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-xiic.c`
- Purpose: Full-featured Xilinx IIC/AXI IIC master driver with interrupt-driven normal mode, atomic transfer mode, dynamic vs standard transaction paths, runtime PM, and timing register programming.
- Important symbols/config: large XIIC register/interrupt map, `struct xiic_i2c`, dynamic-mode constraints (`MAX_READ_LENGTH_DYNAMIC`, quirk `DYNAMIC_MODE_READ_BROKEN_BIT`), runtime PM timeouts, and timing tables for 100k/400k/1M.
- Dependencies: platform/MMIO/IRQ/clock/runtime PM/device properties, optional platform data for predeclared clients, and extensive I2C core support including `xfer_atomic`.
- Integration role: `probe()` maps resources, detects endianness, enables runtime PM, optionally configures clock-frequency-derived timing, requests threaded IRQ, initializes the core, and registers a numbered adapter.
- Risks: state machine is intricate: dynamic vs standard mode, TX/RX FIFO thresholds, SMBus block read special casing, and separate atomic/non-atomic paths. Transfer failure handling relies heavily on reinit/reset and correct interrupt sequencing.
- Study notes: key entry points are `xiic_start_xfer()`, `__xiic_start_xfer()`, `xiic_start_send()`, `xiic_start_recv()`, and `xiic_process()`; reading those together gives the real transaction model.
