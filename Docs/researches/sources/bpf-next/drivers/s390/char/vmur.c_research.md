# Research: sources/bpf-next/drivers/s390/char/vmur.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/vmur.c`
- Purpose: character driver for z/VM virtual unit-record devices (reader, punch, printer), using diagnose 0x14 for reads and CCW write programs for writes.
- Important symbols/config: `struct urdev`/`struct urfile`, minor-number-to-devno mapping, synchronous I/O via `do_ur_io()` and `ur_int_handler()`, and read/write split by device class (`DEV_CLASS_UR_I` vs `DEV_CLASS_UR_O`).
- Dependencies/integration/risks/study notes: integrates ccw driver probing/online/offline with a separate char-device namespace, and uses `diag210`/`diag14` plus device attributes like `reclen`; writer path requires `count % reclen == 0` and caps a single I/O at 511 records. Risks are open serialization complexity, class-dependent behavior hidden behind diagnose calls, and dependence on exact spool/record formats.
