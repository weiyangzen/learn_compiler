# Research: sources/bpf-next/tools/testing/selftests/rlimits/rlimits-per-userns.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rlimits/rlimits-per-userns.c`
Purpose: tests that `RLIMIT_NPROC` accounting is scoped per user namespace rather than globally blocking same-uid services after unsharing `CLONE_NEWUSER`.

Important symbols/configuration: `NR_CHILDS=2`, synthetic uid/gid `60000`, `setrlimit_nproc(1)`, and `I_AM_SERVICE` environment variable split parent and execed service roles. `fork_child()` drops uid/gid, unshares a user namespace, and execs the same binary in “service” mode.

Dependencies/integration: uses `setrlimit`, `setuid/setgid`, `unshare(CLONE_NEWUSER)`, `prctl(PR_SET_PDEATHSIG)`, signals, and `waitpid`. It is a standalone behavioral selftest, not using kselftest macros.

Risks: the parent polls and repeatedly sends `SIGUSR1`; the pass condition specifically expects children to be killed by `SIGUSR1`, so changes in child lifecycle could flip the interpretation. It assumes uid/gid `60000` are settable and meaningful in the environment.

Study notes: the test structure is clever: with `RLIMIT_NPROC=1`, two children only survive if each can create an isolated user namespace service without tripping the parent namespace’s per-user process limit.
