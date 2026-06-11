# Research: sources/bpf-next/tools/perf/bench/sched-seccomp-notify.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/bench/sched-seccomp-notify.c`
- Purpose: benchmarks seccomp user-notification round trips on repeated `gettid` syscalls, optionally enabling synchronous wake-up mode.
- Important symbols: `loops`, `sync_mode`; helper `seccomp()` wrapper; `user_notif_syscall()` installs a BPF seccomp filter that returns `SECCOMP_RET_USER_NOTIF` for `__NR_gettid`; `user_notification_sync_loop()` receives notifications and replies with `USER_NOTIF_MAGIC`.
- Dependencies: seccomp UAPI (`uapi/linux/seccomp.h`), classic BPF filter definitions, `prctl`, `ioctl(SECCOMP_IOCTL_NOTIF_*)`, fork/wait/kill.
- Integration role: `perf bench sched seccomp-notify`; measures overhead of the kernel-to-userspace seccomp notification path.
- Risks: the usage string contains `secccomp-notify` typo; benchmark hardcodes `gettid` and assumes listener creation is supported by the running kernel; child loops forever until parent kills it, so abnormal parent exit would otherwise leave work running, partially mitigated by `PR_SET_PDEATHSIG`.
- Study notes: compatibility fallback defines `SECCOMP_USER_NOTIF_FD_SYNC_WAKE_UP` and `SECCOMP_IOCTL_NOTIF_SET_FLAGS` if missing from headers, showing intent to build against older userspace headers while targeting newer kernels.
