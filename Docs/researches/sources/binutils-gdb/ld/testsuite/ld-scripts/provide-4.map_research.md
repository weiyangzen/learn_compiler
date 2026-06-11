# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/provide-4.map

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/provide-4.map`
Purpose: expected map verifying which `PROVIDE` statements are active or suppressed: `foo`/`bar` suppressed, `baz` and `loc2` active, `loc1`/`loc3` suppressed, `loc4` plain assignment active. Integration role: detailed oracle for `PROVIDE` semantics with existing symbols and `ALIGN(.)`. Risk/study note: the bracketed `\[!provide]` markers encode “not actually provided”.
