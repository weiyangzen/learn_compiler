# Research: sources/bpf-next/drivers/spi/spi-at91-usart.c

Source group: `group-003300-3f6fddfd1cdf`
Grouped report: `Docs/researches/groups/group-003300-3f6fddfd1cdf_research.md`

## `sources/bpf-next/drivers/spi/spi-at91-usart.c`
- Purpose: exposes an AT91 USART peripheral as an SPI controller, with byte-oriented PIO and optional DMA, using USART registers rather than a native SPI block.
- Important symbols: `struct at91_usart_spi` stores MMIO state, completion, IRQ, remaining TX/RX counters, and DMA enable flag; `at91_usart_spi_setup()` precomputes per-device `MR` mode bits into `controller_state`; `at91_usart_spi_transfer_one()` drives either DMA or byte PIO; ISR `at91_usart_spi_interrupt()` handles RX-ready and overrun; DMA completion re-enables RX interrupts.
- Configuration details: controller only advertises 8-bit words and modes `SPI_CPOL | SPI_CPHA | SPI_LOOP | SPI_CS_HIGH`; SPI baud rate is programmed via USART `BRGR`; DMA is used only when `len >= 16`.
- Dependencies/integration: pulls registers/IRQ/clock from the parent USART platform device, not its own resources; uses optional `"cs"` GPIO array; uses runtime/system PM to gate the USART clock and pinctrl states; integrates with generic DMAEngine channels named `"tx"` and `"rx"`.
- Risks: driver assumes both TX and RX are always active (`SPI_CONTROLLER_MUST_RX | MUST_TX`); transfer loop mixes interrupt-driven RX with polling-driven TX, which is simple but fragile under latency; on DMA timeout it returns `-EIO` immediately; `cleanup()` references `struct at91_usart_spi_device`, which is not defined in the visible file and likely should match the `u32 *controller_state` allocation pattern.
- Study notes: this file is a good example of reusing a UART/USART block in synchronous SPI host mode, but it is narrower than a native SPI driver: 8-bit only, message-level mode programming, and a straightforward “RX interrupt or DMA completion” completion model.
