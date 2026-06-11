# Research: sources/bpf-next/drivers/input/touchscreen/gunze.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/gunze.c`
- Purpose: legacy serial (`serio`) driver for Gunze AHL-51S touchscreens.
- Important symbols: fixed 10-byte ASCII packet parser in `gunze_process_packet()`, CR-terminated framing in `gunze_interrupt()`, and simple RS232 input device setup.
- Dependencies/integration: pure serio/input driver with vendor-specific `SERIO_GUNZE` matching; no firmware, PM, or DT/ACPI integration.
- Risks/study notes: parsing uses `simple_strtoul()` over raw packet bytes with minimal validation; bad packets only log warnings and resync on `\r`.
