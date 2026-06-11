# Research: sources/bpf-next/arch/sparc/kernel/rtrap_32.S

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/rtrap_32.S`
- Purpose: SPARC32 low-level trap return path for user and kernel returns.
- Important symbols: `ret_trap_entry`, `ret_trap_kernel`, `ret_trap_continue`, `ret_trap_pull_one_window`, `ret_trap_unaligned_pc`, `srmmu_rett_stackchk`, and runtime patch labels `rtrap_*patch*`.
- Key behavior: tests for reschedule and signal/resume work, calls `do_notify_resume`, drains buffered windows with `try_to_clear_window_buffer`, restores user windows from stack when needed, and validates PC/NPC alignment before `rett`.
- Dependencies/integration: tightly coupled to `thread_info` flags, PSR/WIM register semantics, trap-frame layout, MMU ASIs, and helper routines like `schedule`, `window_ret_fault`, and `do_memaccess_unaligned`.
- Risks/study notes: correctness depends on exact WIM rotation and patch-time instruction replacement for window count/CPU model; user-stack validation is minimal and escalates to fault handlers; this is highly ABI- and microarchitecture-sensitive assembly.
