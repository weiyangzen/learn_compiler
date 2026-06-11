# Research: sources/bpf-next/tools/testing/selftests/landlock/sandbox-and-launch.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/sandbox-and-launch.c`
- Purpose: tiny helper binary that self-sandboxes with `LANDLOCK_SCOPE_SIGNAL`, synchronizes with a parent via pipes, then `execve()`s a target program.
- Key symbols: `ruleset_attr.scoped = LANDLOCK_SCOPE_SIGNAL`; argument protocol is `argv[1]=program`, `argv[2]=child pipe fd`, `argv[3]=parent pipe fd`; after syncing, it rewrites `argv` before `execve`.
- Dependencies: `wrappers.h` syscall shims, `prctl(PR_SET_NO_NEW_PRIVS)`, inherited file descriptors.
- Integration role: used by another selftest (`fs_test.c`, per comment) to verify sandbox persistence across exec and mount-point interactions.
- Risks/study notes: it passes `NULL` envp to `execve()`, so target runs with empty environment. Error messages assume strict 4-argument calling convention.
