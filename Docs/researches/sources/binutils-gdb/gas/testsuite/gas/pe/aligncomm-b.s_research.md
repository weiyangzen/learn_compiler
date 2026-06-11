# Research: sources/binutils-gdb/gas/testsuite/gas/pe/aligncomm-b.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pe/aligncomm-b.s`
Purpose: same PE alignment test but with explicit third `.comm` alignment argument. Symbols/config: `_h/_i/_j/_k` with sizes and alignments `8/4/2/1` plus matching `.drectve` aligncomm strings. Integration role: verifies precedence/consistency between explicit `.comm` alignment and linker directives. Risks/study: compare against `aligncomm-a.s` and `-c/-d`.
