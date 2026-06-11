# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/eh-frame-foo.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/eh-frame-foo.s`
Companion CFI fixture whose `.eh_frame` differs later (`.cfi_offset d10, 8`) after a long common prefix. It also defines `_start`. Study note: the embedded comment explains the exact buffer-overflow scenario being tested in the linker’s EH-frame merge logic.
