# Research: sources/bpf-next/drivers/iio/dummy/iio_simple_dummy.c

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/dummy/iio_simple_dummy.c`
Main reference IIO software-device driver meant as documentation: it defines a broad set of example channels (single-ended/differential voltages, accel, timestamp, DAC output, steps, activity), implements representative `read_raw`/`write_raw` behavior, and wires optional events and triggered buffers. Important symbols are `iio_dummy_channels[]`, `struct iio_dummy_state` usage, `dummy_scales[]`, direct-mode claiming around raw/processed reads, and the software-device probe/remove path via `module_iio_sw_device_driver`; risks/study notes are that much behavior is intentionally synthetic/cached, channel semantics are richer than the backing state, and the file is a pattern catalog for IIO masks, scan types, and optional subsystems rather than hardware-faithful logic.
