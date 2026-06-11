# Research: sources/binutils-gdb/opcodes/xstormy16-dis.c

Source group: `group-000582-e3963a016aba`
Grouped report: `Docs/researches/groups/group-000582-e3963a016aba_research.md`

## `sources/binutils-gdb/opcodes/xstormy16-dis.c`
- Purpose: CGEN-generated xstormy16 disassembler that opens/reuses CPU descriptors, reads instruction bytes, extracts fields via CGEN tables, and prints syntax-driven assembly text.
- Important symbols: `xstormy16_cgen_print_operand`, `print_normal`, `print_address`, `print_keyword`, `print_insn_normal`, `read_insn`, `print_insn`, `default_print_insn`, and public entry `print_insn_xstormy16`.
- Dependencies/config: consumes descriptor data from `xstormy16-desc.*`, opcode/build tables from `xstormy16-opc.h`, BFD endianness/arch data, and generic `disassemble_info` hooks.
- Integration role, risks, study notes: CPU descriptors are cached in a static linked list keyed by isa/mach/endian, which improves reuse but is process-global and never freed here; unknown instructions fall back to `*unknown*`; like the assembler side, this file is generated, so behavior changes should usually flow from CGEN tables/templates rather than manual edits.
