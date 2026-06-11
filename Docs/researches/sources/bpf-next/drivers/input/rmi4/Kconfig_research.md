# Research: sources/bpf-next/drivers/input/rmi4/Kconfig

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/rmi4/Kconfig`
- Purpose: build-time feature matrix for the Synaptics RMI4 stack, including transport drivers and per-function handlers.
- Important symbols/config: `RMI4_CORE`, transports `RMI4_I2C/SPI/SMB`, function switches `RMI4_F03/F11/F12/F1A/F21/F30/F34/F3A/F54/F55`, and helper symbols like `RMI4_2D_SENSOR` and `RMI4_F03_SERIO`.
- Dependencies/integration/risk: shapes object inclusion in the Makefile and conditional code paths in PS/2 Synaptics InterTouch handoff; notable dependency edges are `RMI4_F54` requiring `VIDEO_DEV` compatibility and `RMI4_SMB` being needed for the “better bus” path mentioned in `synaptics.c`.
