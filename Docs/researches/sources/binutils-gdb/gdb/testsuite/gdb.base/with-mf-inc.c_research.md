# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/with-mf-inc.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/with-mf-inc.c`
One half of a multi-file “with” expression test. It defines `xxx1`, `struct S`, global `g_s`, and exported `inc()` mutating `g_s.a`, letting GDB evaluate “with” across TU boundaries. Risk is minimal; the duplicate semicolon in `g_s.a++;` is harmless noise.
