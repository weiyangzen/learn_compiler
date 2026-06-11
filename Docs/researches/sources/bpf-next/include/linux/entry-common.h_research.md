# Research: sources/bpf-next/include/linux/entry-common.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/entry-common.h`
Common syscall entry/exit work orchestration. It defines aggregated `SYSCALL_WORK_ENTER/EXIT` masks and inline flow for `syscall_enter_from_user_mode()`, `syscall_trace_enter()`, `syscall_exit_work()`, and `syscall_exit_to_user_mode()`, integrating ptrace, seccomp, audit, tracepoints, rseq slice handling, and syscall user dispatch. Dependencies are architecture hooks (`asm/entry-common.h`, `asm/syscall.h`) plus scheduler, audit, livepatch, seccomp, and resume-to-user machinery. Integration role is critical control-flow glue between low-level arch entry code and common Linux policy hooks. Risk is ordering sensitivity: comments call out exact sequencing constraints, and returning `-1L` means “skip syscall,” so misuse changes ABI-visible behavior.
