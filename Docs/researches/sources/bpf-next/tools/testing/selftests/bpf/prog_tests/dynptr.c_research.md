# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/dynptr.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/dynptr.c`
- Purpose: dispatcher for a broad dynptr success/failure suite. `verify_success()` selectively autoloads one named program from `dynptr_success`, sets up user data/BSS expectations, and triggers it through one of four harness styles: sleepable attach, SKB test-run, tracepoint+auxiliary skb trigger, or XDP test-run.
- Dependencies/integration: uses `dynptr_success.skel.h`, `dynptr_fail.skel.h`, packet fixtures, and dynamic setup selection via `success_tests[]`. Risks/study notes: wide coverage but orchestration is trigger-heavy; page-size-specific logic for XDP input size and user-pointer tests make environment details matter.
