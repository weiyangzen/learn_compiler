# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-arith-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-arith-1.s`
Purpose: AArch64 SCFI frontend testcase for converting arithmetic instructions into generic instruction (`ginsn`) form. Symbols/config: function `foo`; stack-pointer arithmetic, register-offset adds/subs, extended-register forms, and `ret`. Dependencies/integration: SCFI/ginsn analysis of SP-affecting arithmetic. Risks/study: comments are sparse; study which ops should be tracked as CFA-relevant versus ignored.
