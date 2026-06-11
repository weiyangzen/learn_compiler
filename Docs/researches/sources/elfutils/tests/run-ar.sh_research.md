# Research: sources/elfutils/tests/run-ar.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-ar.sh`
Purpose: broad `ar` regression covering normal create/list/delete flows and nested archives with duplicate and long member names. Important steps: build sorted `objects.list`, create `test.ar`, then compile tiny C objects, assemble `inner2.ar -> inner1.ar -> outer.ar`, and verify `${abs_builddir}/ar-extract-ar` output for symbol tables and raw headers. Integration role is both ordinary archive manipulation and recursive archive parsing/long-name handling. Risks: depends on host `gcc`, shell glob/sort behavior, and exact textual formatting of `ar-extract-ar`; study note: the nested-archive block is the high-value part.
