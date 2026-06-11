# Research: sources/bpf-next/drivers/iio/common/st_sensors/Makefile

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/common/st_sensors/Makefile`
Purpose: object composition for the ST sensor common modules. Important configuration: `st_sensors.o` always includes `st_sensors_core.o`, and conditionally adds `st_sensors_buffer.o` with `CONFIG_IIO_BUFFER` and `st_sensors_trigger.o` with `CONFIG_IIO_TRIGGER`; transport helpers build as separate modules via `CONFIG_IIO_ST_SENSORS_I2C/SPI`. Integration role: the common core can exist without buffer/trigger support, which matches runtime paths in the code where direct-mode reads remain possible without those subsystems. Risks: feature availability is compile-time fragmented, so downstream drivers must guard against missing buffer/trigger helpers. Study notes: namespace exports in the C files line up with this modular split.
