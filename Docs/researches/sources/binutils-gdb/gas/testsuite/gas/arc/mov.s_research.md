# Research: sources/binutils-gdb/gas/testsuite/gas/arc/mov.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/mov.s`
Purpose: comprehensive ARC `mov` coverage. Important symbols/config: reg-reg, shimm/limm, symbol `@foo`, condition suffixes, `.f`, and combined condition+flag forms. Dependencies: move pseudo/real encoding selection and condition handling. Integration role: high-value baseline because `mov` has many encodings and corner cases. Risks/study: includes unusual destination immediate forms like `mov 0,r2`, reflecting ARC operand flexibility.
