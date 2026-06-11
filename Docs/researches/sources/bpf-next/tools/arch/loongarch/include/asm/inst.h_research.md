# Research: sources/bpf-next/tools/arch/loongarch/include/asm/inst.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/loongarch/include/asm/inst.h`
- Purpose: LoongArch instruction-format and emitter header for binary patching/assembly generation in tools.
- Important symbols and deps: opcode enums, packed bitfield structs for multiple encoding formats, `union loongarch_instruction`, GPR enum, and `DEF_EMIT_REG2I16_FORMAT` generating `emit_jirl()`.
- Integration/risk/study notes: bitfield layout is compiler- and endianness-sensitive territory, though this style mirrors kernel practice. The file currently exposes only a small emitter subset, so callers need exact format knowledge for anything else.
