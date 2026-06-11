# Research: sources/bpf-next/tools/testing/selftests/pid_namespace/pidns_init_via_setns.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pid_namespace/pidns_init_via_setns.c`
Purpose: tests that a process can join a parent’s `pid_for_children` namespace via `setns()` and then create PID 1, including a `clone3(set_tid={1,1001})` variant. Important symbols: tests `pidns_init_via_setns` and `pidns_init_via_setns_set_tid`, helper chain `*_wrapper`, `*_child`, `*_grandchild`, and parsing of `/proc/self/status` `NSpid:`. Dependencies/integration: depends on `pidfd.h` helpers (`read_nointr`, `write_nointr`, `sys_clone3`, `ptr_to_u64`), `unshare(CLONE_NEWPID/CLONE_NEWUSER)`, `setns`, and proc namespace files. Risks/study notes: one test tolerates unprivileged mode via `CLONE_NEWUSER`, the `set_tid` variant requires root and assumes procfs remains host-mounted in the outer wrapper.
