# Research: sources/binutils-gdb/gas/testsuite/gas/mt/badoffsetlow.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/badoffsetlow.s`
Purpose: rejects too-small signed branch offset while also exercising expression folding. Symbols/config: labels `label1/label2`, computed offset `((label1-label2)-32765)` intended to become `-32769`. Integration role: combines relocatable expression evaluation with range checks. Risks/study: good example of test author using label delta to hit exact boundary.
