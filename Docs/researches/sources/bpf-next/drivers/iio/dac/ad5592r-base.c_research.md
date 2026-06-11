# Research: sources/bpf-next/drivers/iio/dac/ad5592r-base.c

Source group: `group-001942-d9fe0c25dde2`
Grouped report: `Docs/researches/groups/group-001942-d9fe0c25dde2_research.md`

## `sources/bpf-next/drivers/iio/dac/ad5592r-base.c`
- Shared AD5592R/AD5593R core: builds IIO channels from firmware child nodes, manages DAC/ADC/GPIO mode muxing for 8 pins, handles scale selection, temperature channel math, and optional GPIO chip registration.
- Important symbols are `ad5592r_set_channel_modes()`, `ad5592r_alloc_channels()`, `ad5592r_write_raw()`/`ad5592r_read_raw()`, `ad5592r_gpio_*()` ops, and firmware properties `reg`, `adi,mode`, `adi,off-state`.
- It integrates transport-specific `ad5592r_rw_ops`, regulators, GPIO subsystem, and fwnode parsing; study risks include scale initialization using `ad5592r_get_vref()` without checking for negative error returns, only minimal readback verification after programming modes, and cached state correctness being critical for GPIO/range behavior.
