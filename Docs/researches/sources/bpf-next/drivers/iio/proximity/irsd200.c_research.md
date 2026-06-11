# Research: sources/bpf-next/drivers/iio/proximity/irsd200.c

Source group: `group-001961-fe2450965356`
Grouped report: `Docs/researches/groups/group-001961-fe2450965356_research.md`

## `sources/bpf-next/drivers/iio/proximity/irsd200.c`
- Purpose: I2C/regmap IIO driver for the Murata IRS-D200 PIR sensor, combining raw sample capture, configurable filters/data rate, threshold/count/timer event handling, and triggered-buffer support.
- Important symbols/config: `irsd200_regfields[]` splits interrupt/filter bits out of the flat register map; `irsd200_setup()` disables interrupts, activates the device, and clears latched counters/status; `irsd200_data_rates[]`, `irsd200_lp_filter_freq[]`, and `irsd200_hp_filter_freq[][]` define the exported settings.
- Dependencies/integration: matched by `"murata,irsd200"`; requires I2C, `regmap`, `regmap_field`, regulator `"vdd"`, and a mandatory IRQ; exposes one IIO proximity channel with raw, sample frequency, LP/HP filter frequency, plus threshold event value/running period/running count controls.
- Risks/study notes: `irsd200_write_nr_count()` tries to enforce “timer must be non-zero when count >= 2”, but passes the same pointer twice to `irsd200_read_timer()`, so the zero-timer check is not reliable; HP filter writes only support the visible `0.x` encodings and match by truncated fractional digit; IRQ handling mixes buffer-ready and threshold events and depends on manual status clearing.
