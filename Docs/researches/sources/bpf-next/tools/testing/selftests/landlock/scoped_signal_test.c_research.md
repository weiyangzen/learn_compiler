# Research: sources/bpf-next/tools/testing/selftests/landlock/scoped_signal_test.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/scoped_signal_test.c`
- Purpose: tests `LANDLOCK_SCOPE_SIGNAL` across processes, threads, `setuid` credential synchronization, and SIGURG delivery via socket ownership.
- Key symbols: `is_signaled` / `signal_received` track signal effects; `create_scoped_domain()` enforces signal scoping; `fown` fixture models when sandboxing occurs relative to `fork()` and `fcntl(F_SETOWN)`.
- Configuration: signal fixtures iterate over `SIGTRAP`, `SIGURG`, `SIGHUP`, `SIGTSTP`; scoped domain topology comes from `scoped_base_variants.h`.
- Dependencies: `kill(pid, 0)` permission probing, `pthread_*`, `setuid`, UNIX sockets, `fcntl(F_SETOWN)`, and common test helpers.
- Integration role: covers both direct signal sends and less obvious kernel signal paths (`file_send_sigiotask` from out-of-band socket data), plus confirms thread behavior is not broken by scoping.
- Risks/study notes: `raise(0)`/`kill(...,0)` are permission probes rather than real signal delivery. The `fown` test is especially valuable because it shows signaling depends on when ownership and scoping are established, not only current task state.
