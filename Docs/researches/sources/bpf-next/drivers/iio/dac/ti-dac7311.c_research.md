# Research: sources/bpf-next/drivers/iio/dac/ti-dac7311.c

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/dac/ti-dac7311.c`
Single-channel SPI IIO DAC driver for DAC5311/6311/7311, with resolution selected from `ti_dac_spec[]`, mandatory SPI mode 1 / 16-bit words in probe, and a `"vref"` regulator used for scale reporting. `ti_dac_cmd()` packs power bits plus DAC payload, `ti_dac_get_power()` maps sysfs powerdown state to wire encoding, and sysfs exposes shared powerdown mode plus raw writes; notable risks are that changing powerdown mode while powered down only updates cached state until the next command, no probe-time output initialization is performed, and `write_raw()` computes `power` before taking the mutex, relying on simple cached state.
