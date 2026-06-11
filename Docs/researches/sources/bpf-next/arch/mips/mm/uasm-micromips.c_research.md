# Research: sources/bpf-next/arch/mips/mm/uasm-micromips.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/uasm-micromips.c`
- Purpose: microMIPS encoding backend for the tiny runtime micro-assembler.
- Important symbols/config: `insn_table_MM[]` maps abstract opcodes to microMIPS encodings and supported operand fields; `build_bimm()`, `build_jimm()`, `build_insn()`, and `__resolve_relocs()` encode instructions and PC16 relocations, including little-endian halfword swapping.
- Dependencies/integration: includes shared generator scaffolding from `"uasm.c"` and is used indirectly by `tlbex.c` when microMIPS code needs to be emitted.
- Risks/study notes: many abstract opcodes are marked unsupported with `{0,0}`; callers must avoid them. Endianness handling is specific and easy to break.
