# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cpumask.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cpumask.c`
- Purpose: runs many cpumask kfunc/selftest scenarios by selecting one program name from `cpumask_success.skel.h`, attaching it, forking/waiting once as trigger, and asserting `bss->err` remains zero; failure cases are delegated to `RUN_TESTS(cpumask_failure)`.
- Dependencies/integration: uses libbpf possible-CPU count and program lookup by name. Risks/study notes: program-name-driven matrix means this file is mostly orchestration; semantic coverage lives in the BPF programs named in `cpumask_success_testcases[]`.
