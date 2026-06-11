# Research: sources/binutils-gdb/gold/testsuite/plugin_pr22868_a.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_pr22868_a.c`
Purpose: one IR-side input for the protected-visibility regression. It defines weak `foo(int)` without extra visibility; integration is to combine with file B and confirm the final symbol keeps protected visibility from any contributor. Risk/study: weak binding adds another resolution axis.
