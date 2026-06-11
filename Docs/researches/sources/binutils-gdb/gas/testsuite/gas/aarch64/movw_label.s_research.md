# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/movw_label.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/movw_label.s`
Negative-ish label/register confusion test for `movk` relocation syntax, feeding registers and register-looking expressions where a label/expression is expected. It isolates parser robustness around `#:abs_g0_nc:` operands.
