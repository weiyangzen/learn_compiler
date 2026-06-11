# Research: sources/bpf-next/drivers/input/serio/ams_delta_serio.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/serio/ams_delta_serio.c`
- Purpose: serio adapter for the Amstrad Delta/E3 mailboard keyboard interface fed by an FIQ-managed circular buffer.
- Important symbols: `struct ams_delta_serio`, `check_data()` validating stop/parity bits, `ams_delta_serio_interrupt()` draining the FIQ buffer, regulator-backed open/close.
- Dependencies: board-specific FIQ shared buffer layout (`platform_data/ams-delta-fiq.h`), regulator API, platform IRQ, serio core.
- Integration role: bridges a nonstandard GPIO/FIQ keyboard capture path into ordinary AT keyboard serio consumers.
- Risks: depends on externally supplied platform data buffer with fixed indexing conventions; missing/late regulators cause deferred probe behavior; warning path notes malformed scan words but still forwards bytes with error flags.
- Study notes: the noteworthy part is that low-level serial sampling happens elsewhere; this file only validates and forwards decoded frames.
