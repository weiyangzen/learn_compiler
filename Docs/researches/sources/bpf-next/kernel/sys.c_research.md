# Research: sources/bpf-next/kernel/sys.c

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/sys.c`
- Purpose: this visible portion implements core syscall handlers for priorities, UID/GID changes, process/session identifiers, uname/hostname/domainname, rlimits, rusage, `prctl`, `sysinfo`, and related helpers.
- Important symbols/configuration: exported overflow UID/GID globals and sysctl table; `SYSCALL_DEFINE*` handlers for `setpriority/getpriority`, `set*uid/set*gid`, `getpid/getppid/...`, `setpgid/setsid`, `newuname`, `sethostname`, `prlimit64`, `getrusage`, `prctl`, `sysinfo`; `uts_sem`; many arch hook macros defaulting to `-EINVAL`.
- Dependencies: deep ties to credentials/LSM, namespaces, tasklist locking, mm/rlimit code, proc notifications, seccomp, perf, KSM, rseq, futex, timers, architecture-specific `prctl` backends, and compat syscall support.
- Integration role: central ABI surface for many legacy and modern process-management syscalls; also registers `kernel/overflowuid` and `kernel/overflowgid` sysctls.
- Risks: permission logic is subtle and namespace-aware; many paths mix RCU, `tasklist_lock`, `task_lock`, `mmap_lock`, and per-mm spinlocks; `prctl(PR_SET_MM*)` intentionally exposes dangerous metadata mutation behind capability checks; behavior varies heavily by config and arch hook availability.
- Study notes: treat this as a partial view of `sys.c`; visible patterns worth tracking are “prepare creds -> validate -> LSM hook -> `set_cred_ucounts`/`flag_nproc_exceeded` -> `commit_creds`” and the large `prctl()` option switch as the dispatch hub.
