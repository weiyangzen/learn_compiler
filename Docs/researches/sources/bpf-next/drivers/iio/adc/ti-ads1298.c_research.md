# Research: sources/bpf-next/drivers/iio/adc/ti-ads1298.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads1298.c`
- Purpose: SPI IIO driver for the TI ADS129x/ADS129xR ECG-style ADC family, supporting direct single-shot reads and buffered streaming via DRDY IRQ plus async SPI `RDATA`.
- Important symbols/config: `ads1298_private` owns regulators/clock/regmap/IRQ handshake buffers; `ADS1298_REG_*` and command constants model the wire protocol; `ads1298_channels[]` predefines up to 8 voltage channels with 24-bit signed samples stored as 32-bit CPU-endian.
- Data/control flow: register access is wrapped through custom regmap `reg_read`/`reg_write`; `ads1298_init()` exits default `RDATAC`, identifies channel count from `ID`, sets internal test signal and reference policy; `ads1298_read_one()` uses single-shot mode plus completion; buffered mode uses `ads1298_interrupt()` and `ads1298_rdata_complete()` to pipeline DRDY-triggered `spi_async()`.
- Dependencies/integration: tied to Linux IIO direct/buffer APIs, SPI, regmap, regulator, optional reset GPIO, optional external `clk`, and falling-edge IRQ from DRDY; probe builds the device name dynamically from the chip-reported family/channel count.
- Risks: buffered overrun handling is lossy by design via `rdata_xfer_busy`; single-shot path assumes completion within 50 ms; scale/frequency math depends on correct clock rate and VREF source; register accesses deliberately slow SPI speed to satisfy device decode timing.
- Study notes: good example of mixing regmap with hand-built async data-plane SPI; pay attention to the `RDATA` frame layout (`status + N*24-bit`) and the lockless-but-counted DRDY/SPI handshake around `rdata_xfer_busy`.
