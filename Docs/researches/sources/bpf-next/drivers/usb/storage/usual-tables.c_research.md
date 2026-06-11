# Research: sources/bpf-next/drivers/usb/storage/usual-tables.c

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/usual-tables.c`
- Purpose: builds the exported USB ID table and a separate ignore list for subdriver-owned devices from the unusual-device header fragments.
- Important symbols: `usb_storage_usb_ids[]`, `ignore_ids[]`, `usb_usual_ignore_device()`.
- Dependencies: `unusual_devs.h` plus the many `unusual_*.h` fragments; macro redefinition is used to materialize different table shapes from the same headers.
- Integration role: `usb_storage_usb_ids` is the usb-storage driver match table; `ignore_ids` prevents generic usb-storage from binding hardware owned by specialized transport subdrivers.
- Risks: table generation is entirely macro-driven, so header ordering and conditional compilation determine runtime matching behavior.
- Study notes: the ignore list uses only VID/PID/bcd ranges, not quirks, because its sole job is ownership arbitration.
