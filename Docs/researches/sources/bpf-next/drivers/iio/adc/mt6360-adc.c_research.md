# Research: sources/bpf-next/drivers/iio/adc/mt6360-adc.c

Source group: `group-001933-dfc0ba2c5fd2`
Grouped report: `Docs/researches/groups/group-001933-dfc0ba2c5fd2_research.md`

## `sources/bpf-next/drivers/iio/adc/mt6360-adc.c`
- Purpose: IIO ADC driver for MT6360 exposing direct reads plus triggered-buffer capture for multiple charger/PMU telemetry channels.
- Important symbols/config: `mt6360_adc_read_channel()` serializes conversions with `adc_lock`, programs preferred channel, waits based on `last_off_timestamps[]`, then polls `MT6360_REG_PMUADCRPT1`; `mt6360_adc_read_scale()` and `mt6360_adc_read_offset()` provide channel-specific conversions, including dynamic IBUS scaling from `MT6360_REG_PMUCHGCTRL3`; `mt6360_adc_trigger_handler()` batch-reads active channels into the IIO buffer.
- Dependencies: `regmap`, ktime/delay APIs, IIO triggered-buffer support, parent regmap from the PMIC/MFD.
- Integration role: platform child using parent regmap; supports both sysfs direct mode and buffered triggered acquisition with a soft timestamp channel.
- Risks/study notes: comments document background hardware consumers for `VBAT` and `TS`, which is why the driver validates report-channel identity instead of trusting first completion; the driver always rewrites `PMUADCCFG` and preferred-channel state on exit, so concurrent external users could still interfere if they bypass this driver; scale units are encoded as IIO return types, so readers should verify userspace interpretation rather than assuming SI units from names alone.
