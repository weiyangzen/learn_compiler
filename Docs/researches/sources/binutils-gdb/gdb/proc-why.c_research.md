# Research: sources/binutils-gdb/gdb/proc-why.c

Source group: `group-000338-7f2c8613acc5`
Grouped report: `Docs/researches/groups/group-000338-7f2c8613acc5_research.md`

## `sources/binutils-gdb/gdb/proc-why.c`
- Purpose: pretty-printer for `/proc` stop reasons (`pr_why`) and associated payload (`pr_what`) from `prstatus`/`lwpstatus`.
- Important symbols: `pr_why_table` covers `PR_REQUESTED`, `PR_SIGNALLED`, `PR_SYSENTRY`, `PR_SYSEXIT`, `PR_JOBCONTROL`, `PR_FAULTED`, `PR_SUSPENDED`, `PR_CHECKPOINT`.
- Core behavior: `proc_prettyfprint_why` prints the symbolic reason and, for signal/fault/syscall cases, delegates to the corresponding printers in `proc-utils.h` using `what` as the signal number, fault number, or syscall number.
- Integration role: called from `/proc` status tracing, especially `proc_prettyfprint_status`.
- Dependencies: Solaris `sys/procfs.h` and the event-formatting helpers.
- Risks/study notes: unknown `why` values fall back to generic output. Formatting includes embedded newline behavior and per-case text like “Entry to” / “Exit from”, so callers should not assume line-free fragments.
