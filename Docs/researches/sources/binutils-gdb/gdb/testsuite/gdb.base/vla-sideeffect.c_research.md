# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/vla-sideeffect.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-sideeffect.c`
Defines one-dimensional and two-dimensional VLAs whose extents depend on runtime `n`, fills them, then stops at `/* vla-filled */`. Its purpose is to let GDB inspect VLA expressions without re-triggering side effects from size expressions. Dependencies are just `<stddef.h>` and VLA-capable C; study note is that `n`, `i`, and `j` are reset to zero before the breakpoint for predictable state.
