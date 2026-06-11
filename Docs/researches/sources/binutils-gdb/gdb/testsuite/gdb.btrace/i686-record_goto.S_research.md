# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/i686-record_goto.S

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/i686-record_goto.S`
Generated i686 assembly counterpart to `record_goto.c`, preserving straightforward call nesting among `fun1`..`fun4` and `main` plus DWARF call-site attributes. It is useful when the test needs exact assembly and debug info for 32-bit record-goto behavior rather than whatever the current compiler would emit. Risk is compiler-version-shaped metadata, especially `DW_AT_GNU_all_call_sites` vs tail-call flags.
