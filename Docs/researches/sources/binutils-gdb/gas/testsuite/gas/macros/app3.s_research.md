# Research: sources/binutils-gdb/gas/testsuite/gas/macros/app3.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/app3.s`
Extends the APP/NO_APP toggle test by adding more assembly after returning to `#NO_APP`, defining `label_c`. It checks that parsing resumes normally after an APP block containing a macro expansion. Study note: useful for state-machine regressions in assembler preprocessor mode.
