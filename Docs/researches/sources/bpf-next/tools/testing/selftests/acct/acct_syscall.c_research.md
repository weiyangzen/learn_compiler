# Research: sources/bpf-next/tools/testing/selftests/acct/acct_syscall.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/acct/acct_syscall.c`
Purpose: simple root-only kselftest for `acct()` enabling process accounting and verifying a forked child gets logged. Important symbols are the kselftest plan/result calls, `acct(filename)`, `fork()/wait()`, and the size check on the output file. Integration role: smoke test for the syscall and basic kernel accounting path; risk is dependence on filesystem side effects and a stale-`errno` pattern after `acct()` since `errno` is checked without explicit reset. Study note: the child path just exits, using parent-side file growth as the success signal.
