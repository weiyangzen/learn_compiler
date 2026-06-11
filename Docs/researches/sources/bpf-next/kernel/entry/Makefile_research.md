# Research: sources/bpf-next/kernel/entry/Makefile

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/entry/Makefile`
- Purpose: builds generic kernel entry/exit support objects and strips instrumentation unsafe for `noinstr` code.
- Important symbols/config: disables `KASAN`, `UBSAN`, `KCOV`; adds `-DDISABLE_BRANCH_PROFILING` under `CONFIG_TRACE_BRANCH_PROFILING`; removes stack protector from `common.o`.
- Dependencies/integration: selects `common.o`, `syscall-common.o`, `syscall_user_dispatch.o`, and `virt.o` based on `CONFIG_GENERIC_IRQ_ENTRY`, `CONFIG_GENERIC_SYSCALL`, and `CONFIG_VIRT_XFER_TO_GUEST_WORK`.
- Risks/study notes: build flags are part of correctness here, not just optimization; entry code assumes sanitizers/profilers won’t instrument fragile low-level paths.
