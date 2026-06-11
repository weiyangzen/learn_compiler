# Research: sources/bpf-next/arch/um/os-Linux/helper.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/helper.c`
Purpose: start helper processes or threads on the host, optionally with pre-exec setup, and manage their lifetime. Important symbols: `run_helper()`, `run_helper_thread()`, `helper_wait()`, `os_run_helper_thread()`, `os_kill_helper_thread()`, `os_fix_helper_thread_signals()`. Dependencies: stack alloc/free helpers, `clone()`, pthreads, `execvp_noalloc()`, socketpair-based exec-error reporting. Integration role: generic spawning substrate for host-side utility processes and long-lived helper threads. Risks/study notes: `run_helper()` uses `CLONE_VM` with a stack page and a shared struct, so lifetime ordering is delicate; helper-thread signal masks are intentionally restrictive.
