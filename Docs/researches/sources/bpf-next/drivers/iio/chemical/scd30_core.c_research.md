# Research: sources/bpf-next/drivers/iio/chemical/scd30_core.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/scd30_core.c`
Core IIO driver for Sensirion SCD30, abstracting transport through `scd30_command_t` and exposing CO2, temperature, humidity, pressure-compensation, calibration, buffered capture, IRQ-triggered reads, and PM hooks. Key symbols are `scd30_probe()`, `scd30_read_meas()`, `scd30_float_to_fp()`, `scd30_trigger_handler()`, `scd30_info`, and `scd30_channels`; configuration limits (`*_MIN/*_MAX/*_DEFAULT`) define accepted sysfs/IIO ranges. It depends on `scd30.h`, IIO trigger/buffer APIs, regulators, completions, and an optional IRQ path; transport drivers only provide command execution and device identity. Risks/study notes: `scd30_read()` returns only `scd30_wait_meas_irq()` in IRQ mode and does not call `scd30_read_meas()`, so direct reads appear incomplete; `CMD_TEMP_OFFSET / 10` in `write_raw()` looks suspicious; float-to-fixed conversion is intentionally approximate and worth checking against datasheet scaling.
