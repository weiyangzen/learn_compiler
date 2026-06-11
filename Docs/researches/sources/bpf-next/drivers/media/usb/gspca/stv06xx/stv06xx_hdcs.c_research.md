# Research: sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_hdcs.c

Source group: `group-002261-0bf894ef8fa8`
Grouped report: `Docs/researches/groups/group-002261-0bf894ef8fa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_hdcs.c`
- Purpose: Sensor backend for HP HDCS-1000/1100 and HDCS-1020 devices.
- Important symbols: private `struct hdcs` stores array geometry, power state, and exposure timing constants; `hdcs_set_exposure()` converts user exposure into row/sub-row hardware timing; `hdcs_set_size()` computes centered sensor windows.
- Dependencies/integration: uses generic STV06XX bridge/sensor helpers and installs exposure/gain V4L2 controls through the backend callback table.
- Risks: exposure math is sensor-specific and timing-sensitive, comments note missing locking, and mode/window assumptions come from hardcoded geometry.
- Study notes: probe distinguishes 1x00 vs 1020 by sensor ID; `hdcs_init()` enables STV0600 emulation on STV602, runs bridge/sensor init tables, configures ADC timing, and sets full-array windowing.
