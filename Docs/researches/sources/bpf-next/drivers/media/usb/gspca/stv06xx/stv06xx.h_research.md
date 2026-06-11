# Research: sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx.h

Source group: `group-002261-0bf894ef8fa8`
Grouped report: `Docs/researches/groups/group-002261-0bf894ef8fa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx.h`
- Purpose: Shared bridge constants, `struct sd`, and helper declarations for the STV06XX module.
- Important symbols: bridge register addresses (`STV_I2C_*`, `STV_ISO_*`, `STV_LED_CTRL`, etc.), I2C buffer sizing constants, and bridge type enum `BRIDGE_STV600..BRIDGE_ST6422`.
- Dependencies/integration: included by the core and all sensor backends; `struct sd` is the common per-device state holding selected sensor, `sensor_priv`, skip state, and bridge type.
- Risks: `sensor_priv` is untyped and backend-specific, so lifecycle discipline matters; constants here define hardware ABI across the subtree.
- Study notes: this file also exposes the generic bridge/sensor read/write helper prototypes that backends reuse.
