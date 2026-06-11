# Research: sources/bpf-next/arch/x86/include/asm/text-patching.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/text-patching.h`
- x86 live text patching interface. Declares early/normal poke APIs, batched SMP patching hooks, instruction opcode constants, displacement generation helpers, and INT3 emulation helpers for patched control-flow instructions.
- Integration is jump labels, static calls, alternatives, ftrace-like patching, and kgdb. Risks: patching requires strict instruction-size/ordering rules, UP comments call out NMI/MCE hazards, and emulation helpers directly manipulate `pt_regs` stack/IP state.
