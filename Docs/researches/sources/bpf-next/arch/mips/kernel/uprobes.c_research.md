# Research: sources/bpf-next/arch/mips/kernel/uprobes.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kernel/uprobes.c`
- Purpose: MIPS uprobe arch glue for instruction validation, XOL setup/teardown, trap classification, notifier handling, and uretprobe return-address hijacking.
- Important symbols/config: `arch_uprobe_analyze_insn()`, `is_trap_insn()`, `arch_uprobe_pre_xol()`, `arch_uprobe_post_xol()`, `arch_uprobe_exception_notify()`, `arch_uprobe_abort_xol()`, `arch_uretprobe_hijack_return_addr()`. Rejects unaligned probe addresses and compact branches.
- Dependencies/integration: uses MIPS branch helpers (`__insn_has_delay_slot`, `__compute_return_epc_for_insn`), generic uprobes state (`struct uprobe_task`, `xol_vaddr`, `saved_trap_nr`), and die notifiers for `DIE_UPROBE` / `DIE_UPROBE_XOL`.
- Risks/study notes: current implementation explicitly excludes MIPS16/microMIPS and compact branches. Delay-slot instructions require EPC recomputation before XOL; wrong handling would resume at the wrong PC or mis-handle traps.
