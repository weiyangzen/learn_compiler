# Research: sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_st6422.h

Source group: `group-002261-0bf894ef8fa8`
Grouped report: `Docs/researches/groups/group-002261-0bf894ef8fa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_st6422.h`
- Purpose: Declarations and sensor descriptor for the ST6422 backend.
- Important symbols: `stv06xx_sensor_st6422` sets fixed packet sizes and binds `probe/init/start/stop/init_controls`.
- Dependencies/integration: makes the integrated sensor look like another STV06XX backend to the core.
- Risks: the sensor abstraction is stretched here because this path does not use sensor I2C like the others.
- Study notes: min and max packet sizes are equal per mode, so there is effectively no bandwidth fallback path.
