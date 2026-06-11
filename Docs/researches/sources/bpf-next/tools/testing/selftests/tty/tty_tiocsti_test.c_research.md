# Research: sources/bpf-next/tools/testing/selftests/tty/tty_tiocsti_test.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/tty/tty_tiocsti_test.c`
Purpose: exhaustive kselftest-harness matrix for `TIOCSTI` behavior across controlling-terminal state, `legacy_tiocsti` sysctl, capability presence, and SCM_RIGHTS FD passing. Important symbols: `FIXTURE(tiocsti)`, many `FIXTURE_VARIANT_ADD(...)` cases, privilege helpers `has_cap_sys_admin()`/`drop_all_privs()`, sysctl accessors for `/proc/sys/dev/tty/legacy_tiocsti`, and the two execution paths `run_basic_tiocsti_test()` and `run_fdpass_tiocsti_test()`. Dependencies/integration: depends on PTYs, libcap, `prctl(PR_SET_NO_NEW_PRIVS)`, kselftest harness macros, and kernel `tiocsti()` semantics. Risks/study notes: it assumes UID/GID 1000 exist for privilege dropping, modifies a global sysctl and restores it in teardown, and intentionally demonstrates the opener-vs-current-credentials security property.
