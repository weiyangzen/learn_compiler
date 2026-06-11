# Research: sources/binutils-gdb/opcodes/iq2000-ibld.c

Source group: `group-000554-2044e0283c5a`
Grouped report: `Docs/researches/groups/group-000554-2044e0283c5a_research.md`

## `sources/binutils-gdb/opcodes/iq2000-ibld.c`

Purpose: machine-generated CGEN operand builder/extractor for IQ2000 instructions. It is the low-level glue between `CGEN_FIELDS` values and encoded instruction bits for both assembly (`insert_*`) and disassembly (`extract_*`).

Important symbols/configuration:
- `insert_normal` / `extract_normal`: generic bitfield pack/unpack helpers with range checking, sign extension, PC-relative handling, and support for both integral and byte-buffer instruction representations via `CGEN_INT_INSN_P`.
- `insert_insn_normal` / `extract_insn_normal`: walk instruction syntax and dispatch operand-specific handlers through `cd->insert_operand` / `cd->extract_operand`.
- `iq2000_cgen_insert_operand` / `iq2000_cgen_extract_operand`: generated switch tables mapping each `IQ2000_OPERAND_*` to field positions and special transforms.
- `iq2000_cgen_get_*_operand` and `iq2000_cgen_set_*_operand`: typed accessors around `struct cgen_fields`.
- `iq2000_cgen_init_ibld_table`: installs handler pointers into `CGEN_CPU_DESC`.

Dependencies:
- CGEN core types/macros from `iq2000-desc.h`, `iq2000-opc.h`, `cgen/basic-modes.h`.
- BFD/disassembler hooks (`bfd_vma`, `disassemble_info`, memory readers).
- Error reporting via `opcodes_error_handler` and translated strings from `opintl.h`.

Integration role:
- Used by GAS/libopcodes to encode parsed operands into IQ2000 machine code and decode instruction words back into semantic fields.
- Complements the opcode/format tables in `iq2000-opc.c`; this file knows where operands live, while `.opc.c` knows which instructions exist.

Risks:
- Generated switch tables are repetitive and easy to desynchronize from the architecture description if regeneration is skipped.
- PC-relative and jump target transforms are architecture-specific and subtle: `OFFSET` uses `(value - pc) >> 2` on insert but reconstructs with `pc + 4` on extract; `JMPTARG*` merge upper PC bits.
- `RT_RS` extraction writes `FLD(f_rd_rs) = FLD(f_rs)` rather than `f_rt_rs`; that looks suspicious in isolation and is worth checking against generator intent.
- Range checks are `long`/`unsigned long` based and explicitly note missing `bfd_vma` support in generic helpers.

Study notes:
- Read `insert_normal` and `extract_normal` first; most operand cases are just parameters into those helpers.
- Pay attention to combined operands like `RD_RS`, `RD_RT`, `RT_RS`; they mirror alias register syntax by copying one logical operand into multiple physical fields.
