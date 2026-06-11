# Research: sources/bpf-next/arch/arm/mm/extable.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/extable.c`
Purpose: ARM exception-table fixup hook used when kernel faults land on annotated recoverable instructions. Important symbols/config: `fixup_exception(struct pt_regs *regs)` searches exception tables using the current `instruction_pointer(regs)`, rewrites `regs->ARM_pc` to `fixup->fixup`, and under `CONFIG_THUMB2_KERNEL` clears `PSR_IT_MASK` so IT-state does not corrupt fixup execution. Integration/risk/study notes: tiny but central to robust `copy_*_user`-style fault recovery; the notable ARM-specific subtlety is Thumb2 IT-state cleanup.
