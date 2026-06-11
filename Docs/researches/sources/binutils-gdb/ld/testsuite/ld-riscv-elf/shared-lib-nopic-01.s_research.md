# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/shared-lib-nopic-01.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/shared-lib-nopic-01.s`
Purpose: minimal non-PIC shared-library call-site test with `.option nopic` and an undefined `foo`. Important symbol/config is only `jal foo`, which forces the linker to decide how an unresolved direct call behaves in shared output. Dependency: shared-library link mode and RISC-V relocation policy. Risk/study note: there is no local definition, so expected behavior is entirely in the linker diagnostics or relocation form.
