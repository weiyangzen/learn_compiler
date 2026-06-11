# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-console.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-console.c`
Console-output fixture writing one character at a time via `write(1, ...)` from string `Hello \\\"!\r\n`, then stopping at `after-hello`. It is useful for MI console-stream quoting/escaping tests; the bytewise write avoids stdio buffering surprises.
