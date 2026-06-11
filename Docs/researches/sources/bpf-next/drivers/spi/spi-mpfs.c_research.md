# Research: sources/bpf-next/drivers/spi/spi-mpfs.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-mpfs.c`
Microchip PolarFire SoC SPI controller driver with direct CS mode, 32-frame FIFO, synchronous polling transfer loops, and mode/clock/frame-size programming split across `prepare_message()` and `transfer_one()`. Important details are deferred CS assertion through `pending_slave_select`, two clock-divider modes (`clk_mode`/`clk_gen`), and frame-size changes that temporarily disable the controller; visible risks are mostly in packing assumptions (`n_bytes = roundup_pow_of_two(...)`, so e.g. 24-bit transfers are moved as 4-byte units), while IRQs are only used for overflow/underrun detection rather than normal completion.
