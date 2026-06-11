# Research: sources/bpf-next/tools/testing/selftests/rseq/run_syscall_errors_test.sh

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/run_syscall_errors_test.sh`
- Purpose: wrapper for `syscall_errors_test` with glibc rseq registration disabled.
- Important config: same `GLIBC_TUNABLES` override pattern as other wrappers.
- Dependencies/integration: ensures syscall error testing starts from an unregistered current thread.
- Risks: minimal; same tunable assumption as other scripts.
- Study notes: pairs with `syscall_errors_test.c` to validate raw syscall errno behavior without libc interference.
