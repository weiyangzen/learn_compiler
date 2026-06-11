# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/gotpcrel1d.S

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/gotpcrel1d.S`
Purpose: assembly definitions for `bar` and `plt` using `puts@GOTPCREL` and local string literals. Depends on libc `puts`; integration role is testing GOTPCREL for both tail-jump and call/return style functions. Study note: `plt` calls `puts` once and then tail-jumps to `puts` again with the same argument, stressing distinct call-site shapes.
