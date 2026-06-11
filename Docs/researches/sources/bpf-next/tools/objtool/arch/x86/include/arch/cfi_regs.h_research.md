# Research: sources/bpf-next/tools/objtool/arch/x86/include/arch/cfi_regs.h

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/x86/include/arch/cfi_regs.h`
- Purpose: Defines x86-64 objtool CFI register numbering.
- Important symbols: `CFI_AX..CFI_R15`, `CFI_RA`, `CFI_NUM_REGS`.
- Dependencies: Included by generic CFI handling and x86 backend code.
- Integration role: Indexes both saved-register state and value-tracking arrays in `struct cfi_state`.
- Risks: These numeric assignments are baked into decoder helpers like ModRM/SIB logic and ORC mappings; accidental reordering would be catastrophic.
- Study notes: `CFI_RA` is modeled separately from architectural registers, simplifying unwind state representation.
