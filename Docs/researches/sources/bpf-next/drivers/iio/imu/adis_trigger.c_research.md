# Research: sources/bpf-next/drivers/iio/imu/adis_trigger.c

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/adis_trigger.c`
Purpose: common ADIS trigger/IRQ helper that allocates an IIO trigger and validates IRQ polarity semantics for DRDY versus FIFO-watermark devices. Important symbols are `adis_data_rdy_trigger_set_state()`, `adis_validate_irq_flag()`, and `devm_adis_probe_trigger()`. Integration role: ADIS drivers delegate trigger registration here after they choose `adis->irq_flag` and configure device-side interrupt polarity. Risks/study notes: `unmasked_drdy` forces `IRQF_NO_AUTOEN`, FIFO devices require level IRQs while non-FIFO devices require edge IRQs, and misconfigured firmware IRQ types fail early here rather than in per-driver code.
