# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/syscall-1.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/syscall-1.s`
Purpose: Helper function that writes `"hello world\n"` via raw syscall. Important symbols/config: `cc`, local string `.LC0`, `la.local`, syscall number 64, dangling declaration of `world`. Integration/risk/study: checks local text/data relocation plus ABI register usage for syscalls.
