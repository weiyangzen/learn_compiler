# Research: sources/bpf-next/drivers/iio/magnetometer/st_magn_buffer.c

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/st_magn_buffer.c`
- Purpose/integration: triggered-buffer support for the ST common magnetometer stack. It is the buffer-side companion to `st_magn_core.c`.
- Key symbols/config: `st_magn_trig_set_state()` delegates DRDY IRQ enable/disable to `st_sensors_set_dataready_irq()`, `st_magn_buffer_postenable()`/`predisable()` gate sensor power via `st_sensors_set_enable()`, and `st_magn_allocate_ring()` installs a triggered buffer using generic `st_sensors_trigger_handler`.
- Risks/study notes: intentionally thin wrapper over `st_sensors`; behavior depends heavily on common-library semantics, so debugging buffer issues usually means reading `drivers/iio/common/st_sensors*` alongside this file.
