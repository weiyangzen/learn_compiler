# Research: sources/bpf-next/drivers/spi/spi-sh-sci.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-sh-sci.c`

- Purpose: bitbanged SPI master built on SCI port pins by manually toggling SCSPTR bits.
- Important symbols/configuration: SCSPTR pin mapping macros (`PIN_SCK`, `PIN_TXD`, `PIN_RXD`), `struct sh_sci_spi`, four mode-specific bitbang tx/rx wrappers.
- Core flow: probe maps SCI register window, initializes pin state, sets up `spi_bitbang` callbacks; transfers are then handled by generic bitbang code using `setsck`, `setmosi`, `getmiso`, and optional platform chip-select callback.
- Dependencies/integration: SPI bitbang framework, architecture/platform-specific `struct sh_spi_info`, direct MMIO access to SCI port register.
- Integration role: software SPI fallback where SCI pins are repurposed as GPIO-like lines; chip-select is delegated to platform data callback.
- Risks: no runtime PM/IRQ/DMA, pure software timing; only whatever the bitbang framework can sustain; direct `ioremap`/`iounmap` rather than devm-managed mapping.
- Study notes: most of the actual clocking/data sequencing is in `spi-bitbang-txrx.h`; this file mainly binds hardware pin toggles to the generic bitbang engine.
