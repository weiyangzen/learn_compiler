# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fexit_many_args.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fexit_many_args.c`
Purpose: fexit counterpart to `fentry_many_args.c`, validating both arguments and return value on wide signatures. Important symbols are `test1`..`test3` and result globals; integration is trampoline ABI verification, especially placement of trailing `ret`.
