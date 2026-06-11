# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/shared-lib-nopic-02.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/shared-lib-nopic-02.s`
Purpose: tests non-PIC direct `jal` to a default-visibility locally defined function in shared-library context. `foo_default` is global, typed as `@function`, and returns with `ret`; `_start` is implicit at top-level code. Integration role: verifies whether the linker can resolve a direct call locally without PIC machinery. Risk: visibility and output type drive the result more than instruction semantics.
