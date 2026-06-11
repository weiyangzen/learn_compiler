# Research: sources/bpf-next/include/linux/joystick.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/joystick.h`
- Purpose: tiny kernel-side wrapper over UAPI joystick definitions, selecting a save-data layout constant based on kernel word size.
- Important symbols: `JS_DATA_SAVE_TYPE` mapped to `JS_DATA_SAVE_TYPE_64` or `_32`.
- Dependencies: `<uapi/linux/joystick.h>` and `BITS_PER_LONG`.
- Integration role: lets in-kernel code choose the userspace-compatible serialization format for joystick state.
- Risks: architecture assumption is strict; any non-32/64-bit `BITS_PER_LONG` is a hard compile error.
- Study notes: no behavior here beyond ABI selection.
