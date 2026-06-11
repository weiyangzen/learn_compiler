# Research: sources/bpf-next/drivers/spi/spi-armada-3700.c

Source group: `group-003300-3f6fddfd1cdf`
Grouped report: `Docs/researches/groups/group-003300-3f6fddfd1cdf_research.md`

## `sources/bpf-next/drivers/spi/spi-armada-3700.c`
- Purpose: Marvell Armada 3700 SPI controller driver supporting FIFO transfers, full-duplex register mode, multi-I/O pin modes, explicit clock/prescaler programming, and interrupt-assisted waits.
- Important symbols: `struct a3700_spi` tracks live buffer pointers, IRQ wait mask, byte length, and completion; `a3700_spi_init()` resets and initializes controller state; `a3700_spi_transfer_one_fifo()` handles half-duplex/FIFO-mode traffic; `a3700_spi_transfer_one_full_duplex()` handles simultaneous TX/RX without FIFO mode; `a3700_spi_header_set()` uses header/address counters to align odd-length TX data.
- Configuration details: controller supports mode 3 plus dual/quad flags; speed is capped by `A3700_SPI_MAX_SPEED_HZ` and prescaler logic in `a3700_spi_clock_set()`; FIFO thresholds are programmed per transfer; `num-cs` comes from DT and is mandatory.
- Dependencies/integration: integrates through SPI core `prepare_message`, `transfer_one`, `unprepare_message`, `set_cs`; uses a prepared clock with explicit `clk_enable()`/`clk_disable()` per message; requires IRQ and MMIO platform resources.
- Risks: completion wait logic has a subtle bug pattern: `a3700_spi_wait_completion()` clears `wait_mask` before the post-timeout double-check, so the second check cannot succeed as written; several paths rely on busy-wait loops with short fixed timeouts; FIFO read/write code casts raw buffers to `u32 *`, assuming sufficient alignment.
- Study notes: this file has two distinct transfer models, and the header-counter workaround is central for non-4-byte-aligned TX in FIFO mode. It is a useful reference for how SoC SPI blocks mix command/header engines with FIFO data paths.
