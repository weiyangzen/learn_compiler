# Research: sources/binutils-gdb/gdb/proc-events.c

Source group: `group-000338-7f2c8613acc5`
Grouped report: `Docs/researches/groups/group-000338-7f2c8613acc5_research.md`

## `sources/binutils-gdb/gdb/proc-events.c`
- Purpose: pretty-printers for Solaris `/proc` event sets: syscalls, signals, and hardware faults.
- Syscall support: `init_syscall_table` fills a static `syscall_table[MAX_SYSCALLS]` using many `#ifdef SYS_*` entries; printers map syscall numbers or `sysset_t` membership to symbolic names.
- Signal support: `signal_table` maps standard and Solaris-specific signals to names/descriptions; `proc_prettyfprint_signalset` iterates `0..NSIG` and prints each member.
- Fault support: `fault_table` maps `FLT*` values; `proc_prettyfprint_faultset` iterates the table rather than numeric ranges, avoiding dependence on contiguous fault numbers.
- Integration role: these helpers are consumed by `/proc` tracing/status code, especially `proc-api.c` and `proc-why.c`.
- Dependencies: Solaris headers `sys/procfs.h`, `sys/syscall.h`, `sys/fault.h`, plus the shared declarations in `proc-utils.h`.
- Risks/study notes: syscall table correctness depends on initialization in `INIT_GDB_FILE(proc_events)` before use. `MAX_SYSCALLS` is fixed and “pretty arbitrary”; out-of-range syscall numbers would index unsafely in `proc_prettyfprint_syscall`. Signal comments note alias sensitivity.
