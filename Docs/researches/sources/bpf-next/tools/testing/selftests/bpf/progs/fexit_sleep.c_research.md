# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fexit_sleep.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fexit_sleep.c`
Purpose: sleepable tracing smoke test counting fentry/fexit hits for a selected PID on `sys_nanosleep`. Key symbols are globals `pid`, `fentry_cnt`, `fexit_cnt`, and the two tracing programs; integration is simple attach/counter validation with low algorithmic complexity.
