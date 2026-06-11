# Research: sources/bpf-next/arch/loongarch/kernel/uprobes.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/uprobes.c`
- LoongArch uprobe/uretprobe backend: instruction validation, XOL setup, single-step/simulation hooks, and return-address hijacking.
- `arch_uprobe_analyze_insn()` rejects misaligned addresses and unsupported instructions, chooses between simulation (`ixol[0]=nop`, `simulate=true`) and direct execute-out-of-line, and always appends `UPROBE_XOLBP_INSN`.
- `arch_uprobe_pre_xol()` / `post_xol()` / `abort_xol()` save and restore `current->thread.trap_nr` around XOL execution and redirect `regs->csr_era`.
- `arch_uprobe_skip_sstep()` uses `arch_simulate_insn()` when the original instruction must be simulated instead of executed out-of-line.
- Study note: trap-number sentinel `UPROBE_TRAP_NR` is part of control flow; `arch_uprobe_xol_was_trapped()` returns false only when the sentinel survives.
