# Research: sources/bpf-next/arch/arm/kernel/entry-common.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/entry-common.S`
Purpose: shared syscall entry/exit logic around `vector_swi`, fast/slow return paths, tracing hooks, and syscall tables. Important symbols/config: `ret_fast_syscall`, `ret_to_user`, `vector_swi`, OABI/EABI decoding, `invoke_syscall`, special wrappers (`sys_mmap2`, `sys_*64_wrapper`), and native/OABI syscall tables. Dependencies/integration: sits on top of the register layout/macros from `entry-header.S` and generated syscall-number headers. Risks/study: ABI decoding is subtle, especially mixed OABI compatibility and restart/tracing paths.
