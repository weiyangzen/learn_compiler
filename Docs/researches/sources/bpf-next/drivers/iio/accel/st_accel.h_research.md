# Research: sources/bpf-next/drivers/iio/accel/st_accel.h

Source group: `group-001924-83e469ee902f`
Grouped report: `Docs/researches/groups/group-001924-83e469ee902f_research.md`

## `sources/bpf-next/drivers/iio/accel/st_accel.h`
- Purpose: shared header for ST accelerometer drivers, mainly device-name constants and buffer-trigger API declarations.
- Important symbols: the long list of `*_ACCEL_DEV_NAME` strings is the canonical identity space used across OF/ACPI/I2C/SPI matching and settings lookup; `st_accel_allocate_ring()` and `st_accel_trig_set_state()` are optional buffer hooks.
- Configuration/modeling: `CONFIG_IIO_BUFFER` gates whether buffer support is real or compiled to no-op stubs; `ST_ACCEL_TRIGGER_SET_STATE` abstracts that conditionality for trigger ops.
- Dependencies/integration: consumed by core, transport, and buffer source files; depends on `st_sensors.h` types.
- Risks: the device-name list is ABI-like within this subsystem because settings lookup and match tables depend on exact string identity.
- Study notes: treat this as the shared namespace and feature-switch header for the ST accelerometer family.
