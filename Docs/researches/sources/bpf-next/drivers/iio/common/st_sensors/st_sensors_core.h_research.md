# Research: sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_core.h

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_core.h`
Purpose: tiny local header exposing only `st_sensors_write_data_with_mask()` to sibling source files. Integration role: keeps intra-library coupling minimal; trigger code includes it for active-low interrupt register updates. Risks: none beyond the intentionally narrow surface. Study notes: the public API is not here; it lives in the external common ST headers included by drivers.
