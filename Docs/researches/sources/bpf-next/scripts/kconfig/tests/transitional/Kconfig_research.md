# Research: sources/bpf-next/scripts/kconfig/tests/transitional/Kconfig

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/transitional/Kconfig`
Purpose: positive fixture for transitional-symbol migration across bool/tristate/string/hex/int, precedence, help allowance, disabled values, unsaved promptless values, and conditional defaults. Key configuration: `NEW_*` symbols default from `OLD_* transitional` symbols, module support, precedence variants, `OLD_WITH_HELP`, `NEW_DISABLED(_UNSAVED)`, and `NEW_CONDITIONAL_DEFAULT if DEPENDENCY_TEST`. Dependencies: transitional handling in `symbol.c` plus parser support. Integration role: executable spec for config migration semantics where old names seed new symbols without being rewritten out. Risks/study notes: especially relevant to the `prop && transitional && user value` logic in `sym_calc_value()`.
