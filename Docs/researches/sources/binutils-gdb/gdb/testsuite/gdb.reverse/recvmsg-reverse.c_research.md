# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/recvmsg-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/recvmsg-reverse.c`
Socket-based syscall test that prepares complex ancillary data (`SCM_CREDENTIALS`, `SCM_RIGHTS`) in `wmsg`, then `sendmsg`/`recvmsg`s over a Unix datagram `socketpair`. It is rich in ABI-visible structures (`iovec`, `msghdr`, `cmsghdr`) and thus valuable for reverse recording of multi-buffer, control-message syscalls.
