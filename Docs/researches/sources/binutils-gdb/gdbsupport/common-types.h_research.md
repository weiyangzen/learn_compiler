# Research: sources/binutils-gdb/gdbsupport/common-types.h

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/common-types.h`
- Purpose: defines core scalar types used across the codebase.
- Important symbols: `gdb_byte`, `CORE_ADDR`, `unrelocated_addr`, `LONGEST`, `ULONGEST`, max/min macros, and `tribool`.
- Dependencies: `<inttypes.h>`, `offset-type.h`.
- Integration role: foundational ABI/types header for memory, register, and address manipulation.
- Risks/study notes: `CORE_ADDR` is fixed at `uint64_t` here, so all consumers assume 64-bit host-side address representation even for narrower targets.
