# Research: sources/binutils-gdb/opcodes/nds32-opc.h

Source group: `group-000570-ead9a862526c`
Grouped report: `Docs/researches/groups/group-000570-ead9a862526c_research.md`

## `sources/binutils-gdb/opcodes/nds32-opc.h`
- Purpose: a flat enum catalog of NDS32 instruction IDs, described by the file comment as the enum used for 32/16 conversion.
- Important symbols: `NDS32_INSN_*` covers a very broad ISA surface: base ALU/load-store/branch forms, 16-bit compressed forms, aliases, GP-relative forms, FPU/COP instructions, saturation/audio/DSP extensions, and other specialized variants.
- Dependencies/integration: this header contains no behavior, only symbolic ordinals. In the visible subset it is not directly used by `nds32-asm.c` or `nds32-dis.c`, so its main role appears to be as a stable instruction taxonomy for other conversion/analysis code elsewhere.
- Risks: the enum is monolithic and implicitly numbered. Any reordering would change every later value, so external tables or serialized assumptions would be fragile if they depend on ordinal stability. The breadth of near-duplicate names also makes manual maintenance error-prone.
- Study notes: treat this as an ISA inventory/index rather than executable logic. It is useful for understanding coverage and naming conventions, but not for understanding encoding or parsing mechanics by itself.
