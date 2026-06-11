# Research: sources/bpf-next/tools/testing/selftests/namespaces/cred_change_test.c

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/cred_change_test.c`
- Purpose: exercises user-namespace active-reference tracking across credential changes such as `setuid`, `setgid`, `setresuid`, `setfsuid`, nested user namespaces, and rapid mixed credential churn.
- Important symbols/config: repeated `struct ns_id_req` setup with `ns_type = CLONE_NEWUSER`; helpers `get_userns_fd()`, `sys_listns()`, `NS_GET_ID`; tests center on namespace visibility before/after child exit.
- Dependencies/integration: uses `../filesystems/utils.h` for namespace-setup helpers, `wrappers.h` for the raw `listns` syscall wrapper, and the kselftest harness for assertions/logging.
- Risks/study notes: many child-side credential syscalls ignore `EPERM`, so the suite often proves “no leak if calls fail or succeed” rather than exact credential-transition behavior. Active-state is checked explicitly in only some cases; other tests only validate post-exit disappearance.
