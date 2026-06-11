# Research: sources/bpf-next/tools/testing/selftests/exec/null-argv.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/exec/null-argv.c`
Purpose: checks kernel handling of `execve()` when `argv` is `NULL` or empty; expected behavior is replacement with a single empty string so the new process sees `argc == 1` and `argv[0] == ""`.

Important symbols/configuration: `FORK(exec)` macro, `check_result()`, static `args[] = { NULL }`, `str[] = { "", NULL }`, and five test cases covering combinations of `argv`/`envp`. The process re-execs itself and distinguishes child-vs-runner mode by `argc`/`argv[0]`.

Dependencies/integration: uses `kselftest.h`, `fork`, `waitpid`, and `execve`. This is a targeted kernel ABI regression test for argument normalization during exec.

Risks/study notes: the binary is intentionally self-referential; failures are reported by exit status rather than richer state. The initial `argc` sanity checks also encode backward-compatibility expectations for older kernels.
