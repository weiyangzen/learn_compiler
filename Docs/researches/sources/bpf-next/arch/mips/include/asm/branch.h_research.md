# Research: sources/bpf-next/arch/mips/include/asm/branch.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/branch.h`
Purpose: branch/delay-slot and exception-EPC helpers. Key symbols: `delay_slot()`, `exception_epc()`, `compute_return_epc()`, `MIPS16e_compute_return_epc()`, `isBranchInstr()`, microMIPS constants. Dependencies/integration: used by exception handling, ptrace, and emulation code to recover control flow across MIPS32/microMIPS/MIPS16e formats. Risks/study: delay-slot handling is ISA-mode-sensitive and uses separate helper backends for 16-bit encodings.
