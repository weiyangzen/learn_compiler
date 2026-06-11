# Research: sources/bpf-next/drivers/iio/pressure/st_pressure_core.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/st_pressure_core.c`
- Purpose: Main shared core for multiple ST pressure families, defining channels, per-chip register/settings tables, ABI scale/offset rules, and common probe flow.
- Key symbols: extensive comments deriving pressure and temperature ABI math, channel arrays for legacy/newer parts, `st_press_sensors_settings[]`, `st_press_read_raw()/write_raw()`, `st_press_get_settings()`, and `st_press_common_probe()`.
- Dependencies/integration: tightly coupled to the unseen `st_sensors` framework for ID verification, ODR/fullscale programming, debugfs register access, triggers, and bus setup.
- Risks/study notes: the per-chip settings table is the critical map of WAI values, ODR masks, fullscale gains, DRDY wiring, and SPI multi-read behavior. Most transport-independent behavior is table-driven here.
