# Research: sources/bpf-next/tools/testing/selftests/filesystems/anon_inode_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/anon_inode_test.c`
Purpose: verifies that anon-inode-backed fscontext descriptors from `fsopen("tmpfs", 0)` reject operations that should not apply: `chown`, `chmod`, `execveat`, and reopening through `/proc/self/fd`.

Important symbols/configuration: four harness tests: `anon_inode_no_chown`, `anon_inode_no_chmod`, `anon_inode_no_exec`, `anon_inode_no_open`. Expected errors are `EOPNOTSUPP`, `EACCES`, and `ENXIO`.

Dependencies/integration: `kselftest_harness.h`, wrapper-provided `sys_fsopen()`, and procfs reopening. This is targeted at new mount API file descriptor behavior.

Risks/study notes: `dup2(fd_context, 500)` hardcodes descriptor `500`; fine for test isolation but not elegant. Good concise example of anon inode capability boundaries.
