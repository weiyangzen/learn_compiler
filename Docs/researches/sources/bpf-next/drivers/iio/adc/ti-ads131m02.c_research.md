# Research: sources/bpf-next/drivers/iio/adc/ti-ads131m02.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads131m02.c`
- Purpose: direct-mode SPI IIO driver for the ADS131M02/M03/M04/M06/M08 family, centered on 24-bit framed transfers with mandatory CRC-aware command sequencing.
- Important symbols/config: `ads131m_configuration` captures per-compatible channel tables, reset ACK values, and feature flags for external reference/XTAL; `ads131m_priv` owns one reusable full-frame SPI message plus a mutex protecting multi-cycle command transactions and shared DMA-safe buffers.
- Data/control flow: register reads/writes are explicit 3-cycle command pipelines (`RREG`/`WREG` send, NULL fetch, NULL status/CRC check); `ads131m_adc_read()` sends NULL+input CRC, checks previous STATUS for input-CRC errors, verifies output CRC, then extracts signed 24-bit channel data.
- Dependencies/integration: uses SPI, CRC-ITU-T helpers, regulator bulk enable for `avdd`/`dvdd`, optional `refin`, optional reset controller, optional clock selection via `clock-names = "xtal"` versus default `clkin`, and plain IIO direct-mode reads with shared scale.
- Risks: the driver assumes default 24-bit word length and fixed full-frame transfers for all operations; hardware reset path skips the software reset ACK identity check; scale math for external reference encodes the device’s 0.96 FSR factor by changing both numerator and denominator rather than normalizing.
- Study notes: this file is primarily about protocol rigor, not feature breadth; the key design idea is serializing every SPI exchange so register operations remain atomic across the device’s delayed-response framing model.
