# Research: sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_st6422.c

Source group: `group-002261-0bf894ef8fa8`
Grouped report: `Docs/researches/groups/group-002261-0bf894ef8fa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_st6422.c`
- Purpose: Backend for the integrated ST6422 sensor/bridge variant, configured entirely through bridge registers rather than separate sensor I2C traffic.
- Important symbols: `st6422_mode[]` exposes 162x120 and 324x240-ish raw Bayer modes, with comments explaining hidden garbage lines; `st6422_init()` is a large bridge register script; control setters write bridge registers then commit via `0x143f`.
- Dependencies/integration: fits the same `stv06xx_sensor` backend interface used by external sensors, and relies on the core’s ST6422-specific frame-line skipping.
- Risks: comments acknowledge uncertainty about the hardware model, geometry intentionally mismatches the delivered lines, and `st6422_stop()` does not actually shut anything down.
- Study notes: `setgain()` writes RGB gains separately plus two “mystery” bridge registers, showing this backend is mostly reverse-engineered tuning.
