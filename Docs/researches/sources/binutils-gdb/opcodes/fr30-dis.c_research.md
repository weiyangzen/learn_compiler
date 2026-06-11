# Research: sources/binutils-gdb/opcodes/fr30-dis.c

Source group: `group-000544-6fa8ac7e5112`
Grouped report: `Docs/researches/groups/group-000544-6fa8ac7e5112_research.md`

## `sources/binutils-gdb/opcodes/fr30-dis.c`
- Purpose: generated FR30 disassembler front-end for libopcodes. It reads instruction bytes, selects a matching opcode, extracts fields, and prints mnemonic/operands.
- Important symbols/config: `UNKNOWN_INSN_MSG`, `fr30_cgen_print_operand`, `fr30_cgen_init_dis`, `print_insn`, `default_print_insn`, `print_insn_fr30`. `fr30_cgen_print_handlers[]` installs `print_insn_normal` as the default printer.
- Key target-specific logic: `print_register_list` plus the four hi/low load/store wrappers render FR30 reglist mask operands; `print_m4` prints the signed nibble operand in decimal. `fr30_cgen_print_operand` is the central operand-kind switch mapping `CGEN_FIELDS` members to keyword, numeric, or address printers.
- Dependencies: uses `disassemble_info`, BFD endianness helpers, `cgen_keyword_lookup_value`, `fr30-desc.h`, `fr30-opc.h`, and opcode/extract hooks initialized by `fr30_cgen_init_opcode_table` and `fr30_cgen_init_ibld_table`.
- Integration role: this is the visible FR30 disassembly entry point. `print_insn_fr30` caches `CGEN_CPU_DESC` instances by ISA/mach/endian and then delegates to generic CGEN lookup/extract/print stages.
- Risks: static globals (`cd`, `cd_list`, `prev_*`) make descriptor caching process-global and likely non-thread-safe. Unknown instructions fall back to `cd->default_insn_bitsize / 8`, which is pragmatic but can desynchronize decoding after bad bytes. Operand formatting policy is partly encoded in per-case attribute flags, so generator changes can silently alter display.
- Study notes: the decode path is `print_insn_fr30 -> default_print_insn -> print_insn -> CGEN_EXTRACT_FN -> CGEN_PRINT_FN`. The most FR30-specific parts here are register-list rendering and operand case mapping; the rest is generic CGEN scaffolding.
