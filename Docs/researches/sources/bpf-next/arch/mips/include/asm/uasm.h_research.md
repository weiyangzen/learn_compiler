# Research: sources/bpf-next/arch/mips/include/asm/uasm.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/uasm.h`
- Public interface to the MIPS micro-assembler used to emit instructions and patch relocations/labels at runtime.
- Important symbols: hundreds of `uasm_i*` instruction emitters, convenience ISA-width aliases (`UASM_i_*`), safe 64-bit shift/rotate helpers, `struct uasm_label`, `struct uasm_reloc`, and relocation/branch helper APIs.
- Risks/study notes: this is effectively a code-generation ABI for exception/TLB handler builders; argument ordering macros and 32/64-bit aliases must match actual encoding functions precisely.
