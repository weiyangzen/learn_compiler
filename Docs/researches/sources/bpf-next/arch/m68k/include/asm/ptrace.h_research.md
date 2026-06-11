# Research: sources/bpf-next/arch/m68k/include/asm/ptrace.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/ptrace.h`
Purpose: kernel-side ptrace/register helpers built on the uapi `pt_regs`. Key symbols: `user_mode()`, `instruction_pointer()`, `current_pt_regs()`, single/block-step feature macros. Integration/risk/study: consumed by trap/ptrace/signal code.
