# Research: sources/bpf-next/drivers/iio/dac/ti-dac5571.c

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/dac/ti-dac5571.c`
I2C IIO DAC driver for TI single-channel and quad-channel DAC5571/6571/7571, DAC5573/5574 families, plus DAC081C081/DAC121C081; `dac5571_spec[]` selects channel count and resolution, and probe chooses function pointers for single vs quad wire formats and powerdown commands. Important symbols are `dac5571_cmd_single/quad`, `dac5571_pwrdwn_single/quad`, per-channel `powerdown[]` and `powerdown_mode[]`, OF/I2C match data carrying `struct dac5571_spec *`, and the `"vref"` regulator-backed `SCALE`; main risks are cached values not read back from hardware, mode/state split across arrays, and slightly asymmetric enum sharing (`powerdown_mode` availability is shared by type while actual setting is per-channel).
