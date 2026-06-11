# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/no-shared-1-n64.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/no-shared-1-n64.s`
N64 non-shared relocation testcase around linker-provided `__gnu_local_gp`: uses `%hi/%lo`, `%got`, and `%call16`, plus stores a data pointer. Depends on GP symbol synthesis by ld. Risk/study: mixed relocation classes for the same symbol in N64 mode.
