# Research: sources/bpf-next/arch/loongarch/kernel/lbt.S

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/lbt.S`
Purpose: save/restore/init logic for LoongArch Binary Translation (LBT) state, including SCR registers, emulated x86 flags, and x87 TOP field. Important symbols are `_save_lbt`, `_restore_lbt`, `_init_lbt`, `_save_lbt_context`, `_restore_lbt_context`, `_save_ftop_context`, and `_restore_ftop_context`; `EX` provides fault-tolerant user-context access. Dependencies are THREAD_* offsets, LBT instructions (`movscr2gr`, `x86mfflag`, `x86mftop`), and extable recovery. Integration role: thread context switch support and ptrace/signal ABI export for LBT state. Risks/study notes: `_restore_ftop_context` uses a branch table and masks TOP to 3 bits; context helpers return `-EFAULT` on memory faults but plain thread save/restore do not.
