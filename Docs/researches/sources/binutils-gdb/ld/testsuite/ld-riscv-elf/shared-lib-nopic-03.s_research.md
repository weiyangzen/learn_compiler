# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/shared-lib-nopic-03.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/shared-lib-nopic-03.s`
Purpose: same shape as `shared-lib-nopic-02.s`, but `foo_default` is marked `.hidden`. That makes the test about how hidden visibility changes relocation/linker treatment for a non-PIC direct `jal` inside shared output. Study note: compare against `-02`; the visibility bit is the only material change, so any difference isolates symbol binding rules.
