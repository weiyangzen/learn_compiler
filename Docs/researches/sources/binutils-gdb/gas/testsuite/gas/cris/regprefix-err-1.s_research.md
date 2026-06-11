# Research: sources/binutils-gdb/gas/testsuite/gas/cris/regprefix-err-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/regprefix-err-1.s`
Purpose: negative test for `.syntax register_prefix`, ensuring missing `$` prefixes fail and some unambiguous symbol interpretations still work. It intentionally contrasts behavior before and after switching to `.syntax no_register_prefix`. Study note: comments call out one ambiguity (`[$r12+r10]`) as a deliberate strictness choice.
