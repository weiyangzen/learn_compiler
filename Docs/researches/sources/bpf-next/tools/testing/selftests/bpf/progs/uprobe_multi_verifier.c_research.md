# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_verifier.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_verifier.c`
Purpose: verifier-only checks for allowed return values from `uprobe.session` programs. Important symbols: two `__success` programs returning `0` and `1`, and one `__failure` program returning `2` with expected message. Dependencies/integration: relies on `bpf_misc.h` annotations only. Risks/study: the rule under test is that session uprobes may only return `0` or `1`.
