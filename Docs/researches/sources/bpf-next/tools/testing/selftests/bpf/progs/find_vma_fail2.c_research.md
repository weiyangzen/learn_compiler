# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/find_vma_fail2.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/find_vma_fail2.c`
Purpose: negative test proving task writes inside `bpf_find_vma()` callback are illegal. Important symbols are callback `write_task()` nulling `task->mm` and `handle_getpid()`; integration is another focused verifier rejection case.
