# Research: sources/bpf-next/kernel/kcmp.c

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kcmp.c`
- Purpose: implementation of the `kcmp(2)` syscall, which compares whether two tasks share kernel objects such as files, VM, FS state, sighand, IO context, SysV semaphore undo state, or epoll targets.
- Important symbols/configuration: pointer obfuscation cookies `cookies[KCMP_TYPES][2]`, ordering helper `kcmp_ptr()`, lock helpers `kcmp_lock()`/`kcmp_unlock()`, epoll-specific path `kcmp_epoll_target()`, main syscall `SYSCALL_DEFINE5(kcmp, ...)`, init hook `kcmp_cookies_init()`. `CONFIG_EPOLL` and `CONFIG_SYSVIPC` gate feature support.
- Dependencies: task lookup and ptrace permission checks, `fget_task()`, epoll helper `get_epoll_tfile_raw_ptr()`, signal `exec_update_lock`, random-cookie initialization.
- Integration role: user-facing kernel API for checkpoint/restore and inspection tools that need to compare resource identity without exposing raw kernel addresses.
- Risks: ordering is intentionally artificial, not memory-order truth. Security depends on the cookie scheme not leaking raw pointer relationships. Lock ordering is pointer-address based and must stay symmetric to avoid deadlocks.
- Study notes: the syscall returns a three-valued comparison encoded as `0/1/2`, not a boolean. The file comparison deliberately takes temporary refs only to retrieve stable raw pointers.
