# Research: sources/bpf-next/tools/testing/selftests/filesystems/nsfs/owner.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/nsfs/owner.c`
Purpose: verifies `NS_GET_USERNS` ownership lookup across namespaces and permission behavior after entering a new user namespace.

Important symbols/configuration: custom `pr_err` macro, `NS_GET_USERNS` ioctl number, child that unshares `CLONE_NEWUTS | CLONE_NEWUSER`, and inode comparisons between returned namespace fds and `/proc/<pid>/ns/user`.

Dependencies/integration: raw namespace ioctls, `/proc` namespace files, `prctl(PR_SET_PDEATHSIG)`, and manual fork/signal cleanup. It is a simple standalone ABI probe, not harness-based.

Risks/study notes: the pipe is used only as a one-way lifetime barrier; parent reads EOF after child closes both ends. There is a likely typo bug: after `init_uns = ioctl(uns, NS_GET_USERNS);`, the error check tests `if (uns < 0)` instead of `init_uns < 0`.
