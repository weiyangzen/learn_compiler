# Research: sources/binutils-gdb/gas/testsuite/gas/pe/seh-x64-err-2.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pe/seh-x64-err-2.s`
Purpose: negative test for missing `.seh_endproc`. Symbols/config: `test_missing_endproc` starts `.seh_proc`, sets frame/endprologue, then returns without closing. Integration role: verifies unterminated SEH block diagnostics. Risks/study: isolates block-lifecycle validation.
