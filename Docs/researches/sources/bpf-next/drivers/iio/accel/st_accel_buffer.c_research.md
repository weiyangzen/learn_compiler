# Research: sources/bpf-next/drivers/iio/accel/st_accel_buffer.c

Source group: `group-001924-83e469ee902f`
Grouped report: `Docs/researches/groups/group-001924-83e469ee902f_research.md`

## `sources/bpf-next/drivers/iio/accel/st_accel_buffer.c`
- Purpose: triggered-buffer support for ST accelerometers using the common ST sensor helper layer.
- Important symbols: `st_accel_trig_set_state()` toggles data-ready IRQs; `st_accel_buffer_postenable()` limits enabled axes to the active scan mask before powering the sensor; `st_accel_allocate_ring()` wires `st_sensors_trigger_handler`.
- Configuration/modeling: post-enable narrows enabled axes, pre-disable restores `ST_SENSORS_ENABLE_ALL_AXIS` after disabling the sensor.
- Dependencies/integration: all hardware work is delegated to `st_sensors_set_dataready_irq()`, `st_sensors_set_axis_enable()`, `st_sensors_set_enable()`, and common triggered-buffer setup.
- Risks: assumes `active_scan_mask[0]` fully represents enabled axes; failure path restores all axes, which is safe but broad.
- Study notes: small but important bridge between generic IIO buffering and ST shared sensor control logic.
