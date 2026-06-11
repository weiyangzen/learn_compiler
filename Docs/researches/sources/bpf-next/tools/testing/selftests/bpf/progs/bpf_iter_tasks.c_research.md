# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_tasks.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_tasks.c`
Contains a normal and a sleepable `iter/task` program: the first counts known/unknown TIDs and prints TGID/PID, while the second exhaustively tests `bpf_copy_from_user_task()` and `_str()` across invalid pointers, exact/truncated/padded strings, and page-boundary cases. This file is a concentrated helper-behavior testbed with many global pass/fail counters.
