# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-3b.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-3b.s`
Non-PIC starter with local function `ext`; calls `foo`, then `ext`, and from `ext` builds GP via `__gnu_local_gp`, accesses local data, and tail-calls `bar`. Depends on `3a`. Study linker mediation between local non-PIC and PIC callees.
