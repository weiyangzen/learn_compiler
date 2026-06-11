# Research: sources/bpf-next/arch/parisc/include/asm/alternative.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/alternative.h`
Defines the PA-RISC alternative-instruction format and emission macros. Important symbols are `struct alt_instr`, `ALT_COND_*`, `INSN_PxTLB`, `INSN_NOP`, and the `ALTERNATIVE` / `ALTERNATIVE_CODE` emitters that populate `.altinstructions`; this is a binary contract with runtime patching code, so record layout and condition semantics are the key risk.
