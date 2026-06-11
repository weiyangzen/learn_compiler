# Research: sources/bpf-next/drivers/spi/spi-stm32-ospi.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-stm32-ospi.c`
- Purpose: STM32 MP25 OCTOSPI spi-mem driver for indirect, memory-mapped, DMA, and automatic-polling flash operations.
- Important symbols: `struct stm32_ospi` stores register/MM windows, DMA channels, reset control, per-chip prescalers, mode state, and completions; `stm32_ospi_send()` is the core sequencer building `CR`, `DCR2`, `CCR`, `TCR`, `IR`, and optional `AR`; `stm32_ospi_xfer()` selects MMIO memcpy, DMA, or FIFO polling; `transfer_one_message()` converts generic SPI messages into spi-mem-like ops with dummy-byte merging.
- Dependencies/config: uses `spi_controller_mem_ops`, runtime PM, reset controller, optional reserved-memory mapping for direct reads, DMA `"rx"`/`"tx"`, GPIO CS descriptors, and DT compatible `st,stm32mp25-ospi`.
- Integration role: serves both spi-mem users and generic SPI messages on top of the same hardware sequencing, with mutex serialization around per-flash reconfiguration.
- Risks/study notes: generic `transfer_one_message()` only models dummy/data phases and does not populate opcode/address, so it is suitable only for constrained message patterns; `DCR2` prescaler update uses `|=` without clearing `DCR2_PRESC_MASK`, which looks suspicious for repeated reconfiguration.
