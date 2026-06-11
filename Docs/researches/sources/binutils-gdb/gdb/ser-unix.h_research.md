# Research: sources/binutils-gdb/gdb/ser-unix.h

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/ser-unix.h`
Purpose: declarations for Unix fd-based primitive serial operations.

Important symbols: `ser_unix_read_prim`, `ser_unix_write_prim`.

Dependencies: implemented in `ser-unix.c`.

Integration role: allows Unix backends that are fundamentally “fd plus read/write” to reuse common low-level primitives.

Risks: intentionally narrow API; buffering/async semantics still come from `ser-base.c`.

Study notes: read together with `serial_ops.read_prim/write_prim`.
