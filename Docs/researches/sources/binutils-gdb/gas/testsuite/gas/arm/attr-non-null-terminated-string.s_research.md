# Research: sources/binutils-gdb/gas/testsuite/gas/arm/attr-non-null-terminated-string.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-non-null-terminated-string.s`
Purpose: malformed raw attributes-section test with unterminated string. Important symbols/config: manual `.XXX.attributes` section and raw bytes `'a','b','c'` instead of NUL string. Dependencies: low-level attribute parser robustness. Integration role: negative/tooling edge case around attribute string termination. Risks/study: binary layout is deliberate.
