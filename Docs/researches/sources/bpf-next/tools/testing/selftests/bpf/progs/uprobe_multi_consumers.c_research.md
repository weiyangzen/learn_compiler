# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_consumers.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_consumers.c`
Purpose: multiple-consumer behavior for `uprobe.multi` and `uprobe.session`. Important symbols: `uprobe_result[4]` and four tiny probe programs, with `uprobe_3` returning `1`. Dependencies/integration: mixes multi and session consumers in one object. Risks/study: non-zero return from a session consumer is likely part of the session-flow semantics under test.
