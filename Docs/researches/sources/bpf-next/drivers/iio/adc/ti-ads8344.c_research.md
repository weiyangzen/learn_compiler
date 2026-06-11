# Research: sources/bpf-next/drivers/iio/adc/ti-ads8344.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads8344.c`
- Purpose: minimal SPI IIO driver for the ADS8344, exposing 8 single-ended and 8 differential voltage channels through synchronous conversions.
- Important symbols/config: `ads8344_adc_conversion()` builds the one-byte command (`START`, channel select, single-ended flag, internal clock mode), waits 9 µs, then reads three bytes and reconstructs a 16-bit result from the device’s bit alignment.
- Data/control flow: all reads are direct-mode under a mutex; scale comes straight from the `vref` regulator as `IIO_VAL_FRACTIONAL_LOG2` with 16-bit denominator.
- Dependencies/integration: only SPI, regulator, and core IIO direct-mode APIs are used; there is no trigger, buffer, IRQ, or regmap support.
- Risks: timing is hardcoded with `udelay(9)` and assumes the internal-clock conversion path; differential channel addressing is encoded in `address` values 8-15 and passed directly into the command macro, so understanding the datasheet’s channel map is necessary to validate it.
- Study notes: simple file, mainly valuable for its compact example of mapping mixed single-ended/differential channel topologies into IIO channel descriptors.
