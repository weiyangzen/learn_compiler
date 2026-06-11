# Research: sources/bpf-next/arch/mips/include/asm/uprobes.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/uprobes.h`
- MIPS uprobes arch state definition, including software-breakpoint encodings and per-probe/per-task saved state.
- Important symbols: `uprobe_opcode_t`, `MAX_UINSN_BYTES`, `UPROBE_BRK_UPROBE`, `UPROBE_SWBP_INSN_SIZE`, `struct arch_uprobe`, `struct arch_uprobe_task`.
- Risk/study note: comments explicitly exclude microMIPS handling here; classic 4-byte instruction assumptions could be a porting boundary.
