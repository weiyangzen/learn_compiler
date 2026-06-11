# Research: sources/binutils-gdb/gdb/proc-flags.c

Source group: `group-000338-7f2c8613acc5`
Grouped report: `Docs/researches/groups/group-000338-7f2c8613acc5_research.md`

## `sources/binutils-gdb/gdb/proc-flags.c`
- Purpose: pretty-printer for `prstatus.pr_flags`/`lwpstatus` flag bits in Solaris `/proc`.
- Important symbols: `pr_flag_table` maps `PR_STOPPED`, `PR_ISTOP`, `PR_STEP`, `PR_ASYNC`, `PR_PTRACE`, etc. to names and descriptions; `proc_prettyfprint_flags` emits all matching flag names and optional verbose descriptions.
- Integration role: used by status tracing helpers such as `proc_prettyfprint_status` in `proc-api.c`.
- Dependencies: only Solaris `sys/procfs.h` and shared declarations from `proc-utils.h`.
- Risks/study notes: the table is simple but fully manual; correctness depends on platform header constants. One entry looks suspicious: `PR_MSFORK` is labeled `"PR_PCOMPAT"` in the visible code, which may be a naming/description typo worth checking.
