# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zcmt-fail.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmt-fail.s`
Purpose: negative testcase for `Zcmt` jump-table style compressed ops. Symbols/config: `target`; rejects out-of-range immediates (`-1`, `256`) and wrong operand type (`x0`) for `cm.jt`/`cm.jalt`. Dependencies/integration: tests immediate range checks and operand class validation. Risks/study: tight and clear; paired positive file defines the accepted range.
