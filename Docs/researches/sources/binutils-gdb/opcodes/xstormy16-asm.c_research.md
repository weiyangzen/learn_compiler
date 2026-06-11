# Research: sources/binutils-gdb/opcodes/xstormy16-asm.c

Source group: `group-000582-e3963a016aba`
Grouped report: `Docs/researches/groups/group-000582-e3963a016aba_research.md`

## `sources/binutils-gdb/opcodes/xstormy16-asm.c`
- Purpose: CGEN-generated assembler front-end for xstormy16, with local custom operand parsers layered on top of generic CGEN parse/insert machinery.
- Important symbols: custom helpers `parse_mem8`, `parse_small_immediate`, `parse_immediate16`; main operand dispatcher `xstormy16_cgen_parse_operand`; regex builder `xstormy16_cgen_build_insn_regex`; generic matcher `parse_insn_normal`; top-level assembler entry `xstormy16_cgen_assemble_insn`.
- Dependencies/config: built on CGEN APIs from `xstormy16-desc.h`/`xstormy16-opc.h`, relocation codes like `BFD_RELOC_HI16/LO16`, regex support, and CGEN parse hooks in `CGEN_CPU_DESC`.
- Integration role, risks, study notes: handwritten overrides solve ambiguities CGEN cannot infer, especially label-vs-register memory operands and “small immediate” forms that must avoid relocations; regex generation is case-insensitive-by-construction rather than locale-sensitive; file is marked generated, so durable fixes belong in CGEN sources/templates, not direct edits.
