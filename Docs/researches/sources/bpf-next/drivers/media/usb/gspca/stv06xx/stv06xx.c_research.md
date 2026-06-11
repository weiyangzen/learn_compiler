# Research: sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx.c

Source group: `group-002261-0bf894ef8fa8`
Grouped report: `Docs/researches/groups/group-002261-0bf894ef8fa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx.c`
- Purpose: Core bridge driver for STV0600/602/610 and ST6422 hardware, delegating sensor-specific work to backend descriptors.
- Important symbols: `stv06xx_write_bridge()`, `stv06xx_read_bridge()`, and the generic sensor I2C helpers are the low-level transport layer; `stv06xx_config()` probes backends; `stv06xx_pkt_scan()` parses the chunked stream format.
- Dependencies/integration: depends on `stv06xx_sensor.h`, optional input support, and gspca isoc negotiation hooks; sensor backends provide `probe/init/start/stop/init_controls`.
- Risks: chunk parsing relies on many magic IDs, probe order determines which backend wins, and disconnect/cleanup split ownership of `sensor_priv`.
- Study notes: `stv06xx_isoc_init()` and `stv06xx_isoc_nego()` mutate endpoint max packet size to negotiate bandwidth; ST6422 is special-cased via `sd->to_skip` because its first lines are garbage.
