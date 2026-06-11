# Research: sources/bpf-next/arch/arm/kernel/sys_oabi-compat.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/sys_oabi-compat.c`
Implements old-ABI compatibility wrappers for EABI kernels where structure layout or socket length rules differ. Important symbols are conversion structs (`oldabi_stat64`, `oabi_flock64`, `oabi_epoll_event`, `oabi_sembuf`), marshalling helpers (`cp_oldabi_stat64`, `get_oabi_flock`, `put_oabi_flock`, `epoll_put_uevent`), and syscall wrappers for `stat64`, `fcntl64`, epoll, SysV semaphores, AF_UNIX socket lengths, and `socketcall`; behavior is gated by configs like `CONFIG_EPOLL` and `CONFIG_SYSVIPC`. Integration-wise this is pure userspace ABI translation on top of VFS, epoll, IPC, and networking helpers; risks are deliberate hacks (`sys_oabi_sendmsg()` mutates `msg_namelen` in user memory), extensive copy_to/from_user paths, and the fact that only the explicitly handled OABI shape mismatches are corrected.
