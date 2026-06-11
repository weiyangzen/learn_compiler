# Research: sources/bpf-next/lib/dump_stack.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/dump_stack.c`
- Purpose: generic fallback implementation of `dump_stack()` and common task/stack metadata printing.
- Important symbols: `dump_stack_set_arch_desc`, `dump_stack_print_info`, `show_regs_print_info`, `dump_stack_lvl`, `dump_stack`, and `dump_stack_arch_desc_str`.
- Dependencies/configuration: uses scheduler/task metadata, taint reporting, utsname, build-id support, stop-machine/worker/scx debug printers, and printk CPU synchronization; optional formatting changes under `CONFIG_STACKTRACE_BUILD_ID`.
- Integration role: centralizes standard debug banner output before `show_stack()`, including CPU, UID, PID, taint, kernel release/version, preemption model, optional build ID, hardware name, and worker/stop/scx context.
- Risks/study notes: panic context is special-cased to avoid deadlock on printk CPU sync; arches can override `dump_stack()` but still reuse the shared info-printer helpers.
