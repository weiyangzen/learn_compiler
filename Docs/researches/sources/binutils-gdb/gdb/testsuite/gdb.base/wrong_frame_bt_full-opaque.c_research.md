# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/wrong_frame_bt_full-opaque.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/wrong_frame_bt_full-opaque.c`
Defines `opaque_routine()` as a no-op in a separate TU. Its purpose is to create a simple callee frame so GDB can inspect the caller’s locals/backtrace formatting from the “wrong” frame. No dependencies or runtime risks.
