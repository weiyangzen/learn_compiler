# Research: sources/binutils-gdb/gdb/nat/linux-ptrace.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/linux-ptrace.c`
- Purpose: Linux ptrace support utilities for diagnostics, feature probing, event-option enablement, and waitstatus interpretation.
- Important symbols/configuration: attach-failure reporting (`linux_ptrace_attach_fail_reason*`), ptrace option cache `supported_ptrace_options`, yama scope probe `get_ptrace_scope`, NX/PaX probe `linux_ptrace_test_ret_to_nx`, feature detection `linux_check_ptrace_features`, `linux_enable_event_reporting`, and waitstatus helpers.
- Dependencies/integration: uses procfs helpers, `linux-waitpid`, signal-state restoration, `ptrace`, and architecture-specific register access for the NX test on x86.
- Risks/study notes: feature probing actually forks and traces a child. The NX probe is intentionally invasive and warning-oriented. `supported_ptrace_options` is cached process-wide, so it assumes a single running kernel/behavior.
