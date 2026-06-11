# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-add-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-add-1.s`
Purpose: x86-64 ginsn translation coverage for many `add`/`adc` forms, including unsupported or odd 64-bit-mode cases. Symbols/config: `foo`; stack-affecting adds, memory adds, symbol operands, and `{load}` decorator. Dependencies/integration: x86-to-ginsn translator should classify SP-affecting arithmetic and ignore irrelevant forms safely. Risks/study: mixed-validity set is deliberate for translator robustness.
