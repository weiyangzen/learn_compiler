# Research: sources/binutils-gdb/gdb/netbsd-nat.c

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/netbsd-nat.c`
Purpose: full NetBSD native target implementation on top of `inf_ptrace_target` and the lower-level `nat/netbsd-nat.*` helpers. Important symbols: process metadata helpers `nbsd_pid_to_cwd`, `nbsd_pid_to_kinfo_proc2`, `nbsd_pid_to_cmdline`; thread synchronization via `nbsd_add_threads`; lifecycle hooks `post_startup_inferior`, `post_attach`, `update_thread_list`; VM-map enumeration and `info_proc`; resume/wait logic with `PT_RESUME`/`PT_SUSPEND`/`PT_SETSTEP`/`PT_SYSCALL`; `xfer_partial` delegates signal-info and memory transfers to the nat helpers; `dumpcore` uses `PT_DUMPCORE`. Integration: this is the OS-facing target used by GDB on NetBSD. Risks/study notes: wait handling relies on `PT_GET_SIGINFO` and NetBSD-specific trap codes (`TRAP_LWP`, `TRAP_SCE`, etc.); some events are marked spurious to keep GDB’s core thread model consistent; VM-map and argv/sysctl reads can race live processes.
