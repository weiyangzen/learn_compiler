# Research: sources/bpf-next/drivers/spi/spi-amlogic-spifc-a1.c

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/spi-amlogic-spifc-a1.c`
- Purpose: spi-mem driver for the Amlogic A1 SPIFC flash controller using a user-command path and an internal 512-byte data buffer.
- Important symbols: register blocks `USER_CTRL0..3`, data buffer controls, `SPIFC_A1_USER_CMD/ADDR/DUMMY` encoding macros, and `struct amlogic_spifc_a1`.
- Core logic: `exec_op()` sets per-op clock, clears user state, programs command/address/dummy fields, then performs buffered read/write or no-data request completion; `adjust_op_size()` caps transfers to `512` bytes.
- Dependencies: spi-mem, one MMIO resource, one clock, runtime PM, OF compatible `amlogic,a1-spifc`.
- Integration role: flash-memory-oriented controller with per-op frequency support; no generic SPI transfer path is exposed.
- Risks: controller only handles bounded buffered transfers, so upper layers must split large operations. `ilog2(buswidth)` assumptions require widths that are powers of two. Runtime PM resumes reinitialize hardware each time, so register state must remain fully reconstructible.
- Study notes: hardware init explicitly disables AHB access mode and configures timing registers, signaling this driver uses only the explicit “user” command engine.
