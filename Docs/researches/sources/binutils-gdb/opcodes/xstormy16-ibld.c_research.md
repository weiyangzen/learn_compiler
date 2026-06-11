# Research: sources/binutils-gdb/opcodes/xstormy16-ibld.c

Source group: `group-000583-df54940b0232`
Grouped report: `Docs/researches/groups/group-000583-df54940b0232_research.md`

## `sources/binutils-gdb/opcodes/xstormy16-ibld.c`
- Purpose: machine-generated CGEN instruction builder/extractor for xstormy16. It turns `CGEN_FIELDS` values into encoded instruction bits and decodes instruction bits back into fields for assembler/disassembler paths.
- Important symbols/configuration: `insert_normal` and `extract_normal` are the generic bitfield pack/unpack helpers; `insert_insn_normal` and `extract_insn_normal` walk the syntax stream and delegate per-operand work; `xstormy16_cgen_insert_operand` / `xstormy16_cgen_extract_operand` are the operand switchboards; `xstormy16_cgen_{get,set}_{int,vma}_operand` expose typed accessors over `CGEN_FIELDS`; `xstormy16_cgen_init_ibld_table` installs handler pointers into `CGEN_CPU_DESC`.
- Dependencies: relies on CGEN runtime types/macros from `xstormy16-desc.h`, `xstormy16-opc.h`, `cgen/basic-modes.h`, plus BFD/disassembler services (`bfd_vma`, `disassemble_info`, `read_memory_func`, error handlers). Endianness and integer-vs-byte encoding are abstracted through `cgen_get_insn_value` / `cgen_put_insn_value` and `CGEN_INT_INSN_P`.
- Integration role: this is the executable encoding/decoding layer behind the opcode/syntax tables. `xstormy16-opc.c` defines formats and syntax; this file makes them operational for late operand insertion, disassembly field extraction, PC-relative fixups, and operand accessor plumbing.
- Risks: many operand semantics are hard-coded in switch cases, including PC-relative adjustments (`REL12`, `REL12A`, `REL8_*`), split-field assembly (`ABS24`), and biased memory operands (`HMEM8` adds/subtracts `32512`); mistakes here would silently misencode branches/addresses. Range checks use `long`/`unsigned long`, so host-width assumptions are visible. Unknown operand IDs abort.
- Study notes: start with `xstormy16_cgen_insert_operand` and `xstormy16_cgen_extract_operand`; they encode almost all architecture-specific meaning. The generic helpers are mostly reusable CGEN scaffolding.
