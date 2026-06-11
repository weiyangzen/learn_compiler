# Research: sources/bpf-next/include/linux/hw_breakpoint.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/hw_breakpoint.h`
Purpose: public kernel API for hardware breakpoint/watchpoint setup via perf events. Important symbols: `hw_breakpoint_init()`, `ptrace_breakpoint_init()`, registration/modification APIs for user and wide breakpoints, slot reservation helpers, `hw_breakpoint_is_used()`, and `counter_arch_bp()`; availability is gated by `CONFIG_HAVE_HW_BREAKPOINT` and optionally `CONFIG_HAVE_MIXED_BREAKPOINTS_REGS`. Dependencies/integration: wraps `struct perf_event_attr`/`struct perf_event` and exposes the bridge between perf, ptrace, and arch breakpoint backends. Risks/study notes: non-configured builds mostly return `NULL`/`-ENOSYS`; `hw_breakpoint_init()` sets pinned/sample-period defaults that assume callback-on-every-hit semantics; architecture-specific state lives behind `bp->hw.info`.
