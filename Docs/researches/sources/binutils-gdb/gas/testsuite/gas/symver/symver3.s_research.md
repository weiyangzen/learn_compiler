# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver3.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver3.s`
Purpose: degenerate `.symver foo,foo` test. Important symbols/config: object `foo1`, `.long foo`, identity `.symver`. Dependencies/integration: parser acceptance/normalization of a no-op-looking symver directive. Risks/study notes: useful to define behavior on odd but parseable input.
