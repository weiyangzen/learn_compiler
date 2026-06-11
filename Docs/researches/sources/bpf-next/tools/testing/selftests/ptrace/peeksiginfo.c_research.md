# Research: sources/bpf-next/tools/testing/selftests/ptrace/peeksiginfo.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/ptrace/peeksiginfo.c`
- Purpose: tests `PTRACE_PEEKSIGINFO` for private and shared pending-signal queues plus error paths.
- Important symbols: raw signal queue syscalls `rt_sigqueueinfo`/`rt_tgsigqueueinfo`; `check_direct_path()` validates signal order/content; `check_error_paths()` probes invalid flags, partially read-only buffers, and `EFAULT`.
- Dependencies/integration: ptrace, realtime signals, mmap protection behavior, and per-thread vs process-wide signal queues.
- Risks/study notes: uses fixed custom `si_code` values and blocked `SIGRTMIN`; behavior is very Linux-specific.
