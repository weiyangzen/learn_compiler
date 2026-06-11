# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/jump-inline.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/jump-inline.c`
Tests `jump` behavior around inlined code. `function_inline` is `always_inline` and contains labeled comments (`increment-funct.`, `inline-funct.`), while `main` returns at `out-of-func.`; integration role is line/location control when code has no physical frame. Risk is optimizer dependence, though `always_inline` is deliberate.
