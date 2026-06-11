# Research: sources/bpf-next/drivers/block/swim.c

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/swim.c`
Purpose: Macintosh 68k SWIM floppy controller driver with blk-mq read support and low-level hardware control.

Important symbols/configuration:
- Hardware register overlays: `struct swim`, `struct iwm`.
- Physical/media state in `struct floppy_state`; controller state in `struct swim_priv`.
- Hardware actions/selectors/macros for stepping, motor, eject, mode switching.
- Request path: `swim_queue_rq()` serializes on controller spinlock and only services reads.
- Geometry setup via `floppy_type[]`, `setup_medium()`, `get_floppy_geometry()`.
- Assembly helpers declared extern: `swim_read_sector_header`, `swim_read_sector_data`.

Dependencies:
- Macintosh VIA helpers, platform resources, block layer, and accompanying `swim_asm.S`.

Integration role:
- Legacy floppy block driver tightly coupled to timing-sensitive controller behavior and external assembly routines.
- Exposes up to two `fd*` disks.

Risks:
- Write requests are rejected outright in `swim_queue_rq()`.
- Driver assumes 512-byte sectors in `floppy_read_sectors()`.
- Hardware timing and polling loops are pervasive; little abstraction exists.
- Disk/media state is mutable and partly probed lazily on open/eject.

Study notes:
- `swim_probe()` toggles controller mode and verifies SWIM presence before allocating driver state.
- `floppy_open()` powers the motor, configures MFM mode, and may refresh medium geometry if previously ejected.
- Registration uses `FLOPPY_MAJOR` and removable/no-part flags.
