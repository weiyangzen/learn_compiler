# Research: sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_hdcs.h

Source group: `group-002261-0bf894ef8fa8`
Grouped report: `Docs/researches/groups/group-002261-0bf894ef8fa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_hdcs.h`
- Purpose: HDCS register map, constants, init tables, and backend descriptors.
- Important symbols: `HDCS_*` register macros, `HDCS_REG_CONFIG(sd)` / `HDCS_REG_CONTROL(sd)` abstractions, `stv_bridge_init`, `stv_sensor_init`, and the `stv06xx_sensor_hdcs1x00` / `stv06xx_sensor_hdcs1020` descriptors.
- Dependencies/integration: consumed by `stv06xx_hdcs.c` and indirectly by the STV06XX core via exported backend objects.
- Risks: object definitions live in the header, so the build model must ensure single ownership; packet-size limits are fixed constants rather than runtime-derived.
- Study notes: the header encodes different default array sizes and timing assumptions for 1x00 vs 1020.
