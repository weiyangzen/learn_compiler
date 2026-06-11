# Research: sources/bpf-next/tools/objtool/arch/loongarch/include/arch/cfi_regs.h

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/loongarch/include/arch/cfi_regs.h`
- Purpose: Defines LoongArch register numbers as objtool CFI indices.
- Important symbols: `CFI_RA`, `CFI_SP`, `CFI_A0`, `CFI_FP`, `CFI_S0..CFI_S8`, `CFI_NUM_REGS`, `CFI_BP`.
- Dependencies: Included by generic CFI code via `include/objtool/cfi.h` and by LoongArch backend code.
- Integration role: Makes backend-decoded register references line up with generic unwind-state arrays.
- Risks: The numbering must exactly match backend decoding and ORC encoding expectations; any mismatch corrupts unwind analysis.
- Study notes: `CFI_BP` is just an alias for `CFI_FP`, reflecting LoongArch’s frame-pointer naming.
