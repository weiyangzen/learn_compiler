# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/lib.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/lib.c`
Purpose: common process-sync/platform helpers for PMU selftests. Key symbols: pipe-based `sync_with_child()/wait_for_parent()/notify_parent*()`, child lifecycle helpers `wait_for_child()/kill_child_and_wait()/eat_cpu()`, `/proc/self/maps` parser, and `require_paranoia_below()`. Integration role: shared scaffolding for forked workloads and environment detection. Risks/study notes: `eat_cpu()` is declared to return `pid_t` but semantically returns the test function’s status code, which is API-confusing; `parse_proc_maps()` is best-effort and only records executable libc/vdso mappings.
