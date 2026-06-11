# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_local_storage.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_local_storage.c`
- Purpose: exercises task-, inode-, and socket-local storage maps via both direct map syscalls and LSM-triggered behavior.
- Key symbols: `check_syscall_operations()` covers lookup/create/read/delete lifecycle on a local storage map; `run_self_unlink()` execs a copied `rm` binary that tries to unlink itself; `TEST_STORAGE_VALUE` is the expected stored payload.
- Execution path: loads/attaches `local_storage`, opens a pidfd for current task, validates task storage syscalls, copies `/bin/rm` into a temp dir for inode-storage checks, runs self-unlink expecting `EPERM`, moves the binary to trigger rename-path handling, then starts an IPv6 server to exercise socket storage.
- Dependencies/integration: depends on `local_storage.skel.h`, `network_helpers.h`, `task_local_storage_helpers.h`, LSM hooks on the BPF side, and kernel support for `pidfd_open`.
- Risks/study notes: uses shell `cp`, `mv`, `rm -rf`; mixes positive storage-map syscall tests with policy enforcement checks via `skel->data->{task,inode,sk}_storage_result`.
