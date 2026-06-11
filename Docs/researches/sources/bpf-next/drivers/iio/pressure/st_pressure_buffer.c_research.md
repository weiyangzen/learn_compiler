# Research: sources/bpf-next/drivers/iio/pressure/st_pressure_buffer.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/st_pressure_buffer.c`
- Purpose: Shared triggered-buffer glue for ST pressure sensors.
- Key symbols: `st_press_trig_set_state()` delegates DRDY IRQ enable/disable, while postenable/predisable toggle sensor enable state through `st_sensors_set_enable()`.
- Dependencies/integration: buffer setup uses common `st_sensors_trigger_handler` and exports `st_press_allocate_ring()`.
- Risks/study notes: all interesting data formatting is delegated to the common ST sensors layer; this file is pure mode plumbing.
