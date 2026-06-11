# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/nested-subp3.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/nested-subp3.c`
Most complex nested-subprogram case: recursive/indirect call paths mean two `parent` block instances can exist, and nested `child` must reference the correct one via static link. Integration role is verifying GDB resolves non-local variables to the right lexical instance, not merely the nearest stack frame.
