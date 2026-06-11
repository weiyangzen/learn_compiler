# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/red.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/red.json`
Purpose: validates RED qdisc flag combinations and class exposure. Important symbols are RED-required parameters (`limit`, `avpkt`, `min`, `max`) plus flags `adaptive`, `ecn`, `harddrop`, `nodrop`, with one explicit invalid case for `nodrop` alone. Integration role: ensures tc/kernel accept or reject specific RED combinations and emit expected textual config. Risks/study notes: the file is entirely format-based; it does not inspect operational RED statistics or marks/drops, and the permissiveness of `ecn harddrop nodrop` is treated as intentional.
