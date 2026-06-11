# Research: sources/bpf-next/drivers/usb/storage/sierra_ms.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/sierra_ms.h`
- Purpose: tiny header exposing the Sierra Wireless mass-storage initializer hook used by usb-storage unusual-device entries.
- Important symbol: `sierra_ms_init(struct us_data *us)`.
- Dependencies: relies on `struct us_data` being visible from includers; no local includes, so it is a pure forward API declaration.
- Integration role: referenced from the unusual device table in `unusual_devs.h` and included by `usb.c`.
- Risk/study note: behavior is entirely elsewhere; this file only establishes the ABI between the core driver and the Sierra-specific init routine.
