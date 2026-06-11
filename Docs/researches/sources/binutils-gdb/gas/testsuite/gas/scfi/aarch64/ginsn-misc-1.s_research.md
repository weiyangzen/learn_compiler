# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-misc-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-misc-1.s`
Purpose: AArch64 SCFI/ginsn graceful-handling test for misc instructions and unsupported-but-legal syntax. Symbols/config: `symbol` data plus function `foo`; `adrp`, `movk`, `prfm`, MTE instructions, `addg`, sign/zero register cases, and loads that should not imply callee-save restores. Dependencies/integration: ginsn creator must ignore or conservatively handle many non-CFA-affecting ops. Risks/study: comments document subtle non-restore cases.
