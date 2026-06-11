# Research: sources/bpf-next/drivers/usb/storage/unusual_datafab.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/unusual_datafab.h`
- Purpose: unusual-device table for Datafab CompactFlash / multi-card-reader hardware.
- Important entries: one primary reader plus multiple vendor-rebranded devices; one entry sets `US_FL_SINGLE_LUN`.
- Dependencies: enabled only with `CONFIG_USB_STORAGE_DATAFAB{,_MODULE}`.
- Integration role: lets the build generate ignore/match tables for a dedicated `USB_PR_DATAFAB` transport.
- Risk/study note: comments explicitly note uncertain support for some IDs, so this table is partly conservative compatibility policy rather than fully validated hardware coverage.
