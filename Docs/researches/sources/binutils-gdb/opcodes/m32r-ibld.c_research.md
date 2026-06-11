# Research: sources/binutils-gdb/opcodes/m32r-ibld.c

Source group: `group-000560-d86ebf2ba4b3`
Grouped report: `Docs/researches/groups/group-000560-d86ebf2ba4b3_research.md`

## `sources/binutils-gdb/opcodes/m32r-ibld.c`
Purpose: generated instruction builder/extractor for M32R. It is the bitfield codec that maps `CGEN_FIELDS` to binary instructions and back.

Important symbols/configuration: `insert_normal` and `extract_normal` are the generic bitfield workers. `insert_insn_normal` and `extract_insn_normal` walk instruction syntax to apply per-operand insert/extract handlers. `m32r_cgen_insert_operand` and `m32r_cgen_extract_operand` are the target-specific operand switches. The `get/set_*_operand` helpers expose `CGEN_FIELDS` values generically.

Dependencies: `m32r-desc.h`/`m32r-opc.h` enums and attrs, CGEN mode support, disassembly extract info, and target endianness/size properties from the CPU descriptor.

Integration role: assembler code uses this after parsing, and disassembler code uses it before printing. `m32r_cgen_init_ibld_table` wires these handlers into `CGEN_CPU_DESC`.

Risks: encoding rules are duplicated in switch logic instead of derived purely from tables. Range checks depend on `long` width and on signed/unsigned attribute flags. PC-relative transforms are target-specific and easy to miss: `disp8` uses word-aligned `pc & -4`, while `disp16`/`disp24` use `pc` directly. `imm1` has a visible bias transform (`value - 1` on insert, `+ 1` on extract).

Study notes: because `CGEN_INT_INSN_P` is enabled, the code mostly edits whole instruction integers and delays target byte-order conversion until needed. This file is the clearest place to study actual encoded bit positions and relocation arithmetic.
