# Research: sources/bpf-next/drivers/iio/humidity/hts221_buffer.c

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/humidity/hts221_buffer.c`
Purpose: HTS221 buffered/trigger support and DRDY IRQ configuration. Important symbols: `hts221_trig_set_state()`, `hts221_trigger_handler_thread()`, `hts221_allocate_trigger()`, buffer setup ops, and `hts221_buffer_handler_thread()`. Dependencies: regmap updates for DRDY polarity/open-drain/enable, optional platform data `st_sensors_platform_data`, IIO trigger registration, and triggered buffer setup. Integration role: when IRQ is present, this file turns HTS221 into a triggered buffered device by wiring sensor DRDY to an IIO trigger and bulk-reading humidity then temperature samples. Risks/study notes: the interrupt handler assumes humidity-ready implies both channels are ready; open-drain mode forces `IRQF_SHARED`; `iio_trigger_notify_done()` signals `hw->trig`, not `indio_dev->trig`, which is correct only because they are paired here.
