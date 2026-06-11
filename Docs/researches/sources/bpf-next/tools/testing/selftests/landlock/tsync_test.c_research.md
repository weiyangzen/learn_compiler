# Research: sources/bpf-next/tools/testing/selftests/landlock/tsync_test.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/tsync_test.c`
- Purpose: validates `LANDLOCK_RESTRICT_SELF_TSYNC` semantics across threads, including implicit `no_new_privs` propagation, diverged domains, concurrent enablement, syscall interruption/restart, and special no-ruleset flag combinations.
- Key symbols: `create_ruleset()` returns a simple FS ruleset; `idle()` supplies cancelable sibling threads; `thread_restrict()` races TSYNC callers; `signaler_thread()` hammers `SIGUSR1` during kernel wait paths.
- Configuration: `NUM_IDLE_THREADS=200` is tuned to force multi-wave sibling preparation; `tsync_without_ruleset` variants exercise TSYNC plus logging flags and expected `EBADF`/success behavior.
- Dependencies: pthreads, signals, `prctl(PR_SET_NO_NEW_PRIVS)`, Landlock flags like `LANDLOCK_RESTRICT_SELF_LOG_SUBDOMAINS_OFF`.
- Integration role: specifically targets kernel tsync implementation details, especially cancellation/restart behavior that should be invisible to userspace.
- Risks/study notes: timing-sensitive by design, though comments explain how the thread count widens the interruption window. This file is more about kernel concurrency guarantees than access control policy.
