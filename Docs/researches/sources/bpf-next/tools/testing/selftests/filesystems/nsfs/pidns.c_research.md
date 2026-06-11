# Research: sources/bpf-next/tools/testing/selftests/filesystems/nsfs/pidns.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/nsfs/pidns.c`
Purpose: verifies `NS_GET_PARENT` on PID and user namespaces created via `clone(CLONE_NEWUSER | CLONE_NEWPID)`.

Important symbols/configuration: `struct cr_clone_arg` provides a manually aligned clone stack, infinite-loop `child()`, ioctls `NS_GET_USERNS` and `NS_GET_PARENT`, and loop over namespace types `"pid"` and `"user"` comparing returned parent namespace inode against `/proc/self/ns/<type>`.

Dependencies/integration: raw `clone`, namespace ioctls, procfs namespace files, and manual cleanup by `SIGKILL`. It is another direct nsfs ABI test without the kselftest harness.

Risks/study notes: after obtaining a parent namespace fd, a second `NS_GET_PARENT` is expected to fail with `EPERM`, encoding the traversal boundary. The explicit manual stack setup is a useful reminder that this older test does not use `clone3()` helpers.
