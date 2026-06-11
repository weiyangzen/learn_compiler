# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-2.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-2.s`
Negative test aimed at later fixup/application stages: undefined-symbol move, out-of-range immediates, impossible `mov` immediates, and bad load offsets. The comment explicitly notes this file exists because earlier parser errors would suppress `md_apply_fix` diagnostics.
