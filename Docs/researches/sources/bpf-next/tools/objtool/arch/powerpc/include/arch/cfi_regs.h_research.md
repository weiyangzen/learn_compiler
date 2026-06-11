# Research: sources/bpf-next/tools/objtool/arch/powerpc/include/arch/cfi_regs.h

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/powerpc/include/arch/cfi_regs.h`
- Purpose: Defines PowerPC CFI register indices.
- Important symbols: `CFI_BP`, `CFI_SP`, `CFI_RA`, `CFI_NUM_REGS`.
- Dependencies: Pulled into generic `cfi.h` and PowerPC backend code.
- Integration role: Establishes a compact 33-slot register namespace with LR represented as `CFI_RA`.
- Risks: Very sparse definition versus x86/LoongArch means backend code must know that almost all general registers are implicit array slots except SP/RA aliases.
- Study notes: `CFI_SP` is defined as `CFI_BP`, reflecting objtool’s generic “base pointer” slot reuse for PowerPC stack pointer semantics.
