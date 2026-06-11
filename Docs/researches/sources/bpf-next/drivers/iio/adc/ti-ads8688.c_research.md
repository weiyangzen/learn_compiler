# Research: sources/bpf-next/drivers/iio/adc/ti-ads8688.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads8688.c`
- Purpose: SPI IIO driver for ADS8684/ADS8688, supporting direct reads, triggered buffered sampling, and per-channel programmable input range/offset.
- Important symbols/config: `ads8688_range_def[]` is the core table, mapping logical range mode to scale, offset, and programming-register value; sysfs attributes expose available scales and offsets; `range[]` in state tracks current per-channel mode.
- Data/control flow: `ads8688_read()` issues a manual-channel command followed by a NOOP frame to fetch the result; writes to range/offset are translated into program-register writes with mode validation; triggered buffering iterates active channels and performs one synchronous read per channel.
- Dependencies/integration: SPI plus optional `vref` regulator; IIO direct and triggered-buffer APIs; no IRQ-specific hardware flow beyond the generic buffer trigger framework.
- Risks: `ads8688_reset(indio_dev)` is called in probe with its return value ignored; scale/offset writes are constrained by cross-coupled range semantics, especially disallowing an offset-0 transition out of the widest bipolar mode; buffer capture is N synchronous channel reads, not one burst frame, so throughput scales poorly with channel count.
- Study notes: the interesting part is how IIO writable `scale` and `offset` are used as the public API for device range selection.
