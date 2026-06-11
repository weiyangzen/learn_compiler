# Research: sources/bpf-next/drivers/hid/hid-betopff.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-betopff.c`
- Purpose: Adds simple rumble support for Betop-based controllers using the first HID output report.
- Important symbols/config: `struct betopff_device`; `hid_betopff_play` writes left/right motor strengths into `report->field[2]` and `[3]`; `betop_probe` optionally sets `HID_QUIRK_MULTI_INPUT` from `id->driver_data`.
- Dependencies: input memless FF, HID output-report transport, generic hid-core parse/start.
- Integration role: after parse/start (without generic FF), `betopff_init` validates the output report, zeros all values, registers `FF_RUMBLE`, and sends an initial report.
- Risks/study notes: `betop_probe` ignores the return value from `betopff_init`, so FF setup failure does not surface; hard-coded use of fields 2/3 means descriptor compatibility is critical.
