# Research: sources/bpf-next/drivers/input/touchscreen/sis_i2c.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/sis_i2c.c`
- Purpose: SiS 9200-family multitouch I2C driver that parses controller packets with optional area, pressure, scan-time, and CRC.
- Key symbols/config: `sis_read_packet()` decodes report type/layout and validates CRC for touch packets; `sis_ts_report_contact()` maps controller IDs into MT slots and scales area; `sis_ts_handle_packet()` handles multi-packet tails.
- Dependencies/integration: raw I2C receive, optional attention/reset GPIOs, threaded IRQ, OF match `"sis,9200-ts"`, MT slot tracking via `input_mt_get_slot_by_key()`.
- Risks/study notes: packet parsing is compact but format-sensitive; second packet handling assumes up to five contacts in the first packet; error paths mostly abort the frame, so malformed traffic can drop events without local recovery.
