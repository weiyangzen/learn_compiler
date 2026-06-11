# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind.c`
Deliberately frame-corrupting target for unwinder tests. `corrupt_frame_outer/inner` temporarily overwrite saved frame pointers using `__builtin_frame_address(0)` and restore them just before the breakpoint, so GDB needs custom unwinding knowledge to recover the backtrace. Risks: highly ABI-specific assumptions about frame layout and compiler behavior are explicit in comments.
