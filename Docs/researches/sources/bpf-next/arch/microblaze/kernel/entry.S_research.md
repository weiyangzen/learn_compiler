# Research: sources/bpf-next/arch/microblaze/kernel/entry.S

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/entry.S`
Central low-level control path for syscalls, traps, interrupts, context switching, KGDB, MB manager, cache helpers, and vector-table installation. Important symbols/macros include `SAVE_REGS`, `SAVE_STATE`, `ret_from_trap`, `ret_from_exc`, `_interrupt`, `_switch_to`, `sys_call_table`, and the `microblaze_trap_handlers` metadata consumed by the unwinder; it depends on generated offsets, per-CPU slots, MMU/MSR semantics, and signal/ptrace helpers. This file is the highest-risk integration point in the subset because every C/asm ABI, return-state bit, and vector offset must agree exactly.
