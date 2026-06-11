# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zicbom-fail.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicbom-fail.s`
Purpose: negative coverage for cache-block management operand validation. Symbols/config: `target`; rejects nonzero/odd expressions and bare-register forms for `cbo.clean`, `cbo.flush`, `cbo.inval`. Dependencies/integration: tests memory-operand syntax and alignment/offset restrictions for `Zicbom`. Risks/study: the invalid expressions show the parser must accept expressions before semantic rejection.
