# Research: sources/binutils-gdb/opcodes/fr30-desc.h

Source group: `group-000544-6fa8ac7e5112`
Grouped report: `Docs/researches/groups/group-000544-6fa8ac7e5112_research.md`

## `sources/binutils-gdb/opcodes/fr30-desc.h`
- Purpose: generated FR30 CPU descriptor header for CGEN; it defines the architecture-wide enums, attribute bit layouts, and extern declarations that the FR30 assembler/disassembler/build-extract code shares.
- Important symbols/config: `CGEN_ARCH fr30`, `CGEN_MIN_INSN_SIZE 2`, `CGEN_MAX_INSN_SIZE 6`, `CGEN_MNEMONIC_OPERANDS`, `MAX_ISAS 1`, `MAX_OPERANDS 49`, `MAX_OPERAND_INSTANCES 8`. These fix the instruction model used by later files.
- Key type/enums: operand nibble enums (`INSN_OP1..5`), condition codes (`INSN_CC`), register name enums (`GR_NAMES`, `CR_NAMES`, `DR_NAMES`), ifield types (`IFIELD_TYPE`), hardware types (`CGEN_HW_TYPE`), operand types (`CGEN_OPERAND_TYPE`), and instruction/operand/ifield/hardware attribute enums.
- Dependencies: includes `opcode/cgen.h` and exports extern tables/keywords such as `fr30_cgen_ifld_table`, attribute tables, register keyword tables, and `fr30_cgen_hw_table`. All later FR30 CGEN glue depends on these declarations.
- Integration role: this is the shared ABI contract for generated FR30 opcode metadata. `fr30-dis.c`, `fr30-ibld.c`, and `fr30-opc.c/h` rely on the enum values staying synchronized with generated tables and field layouts.
- Risks: machine-generated enum ordering is semantically significant; aliases like `H_GR_AC = 13`, `H_GR_FP = 14`, `H_GR_SP = 15` intentionally overlap general registers, so consumers must treat them as naming aliases, not distinct registers. Attribute accessors assume CGEN bitset layout and are easy to misuse if edited manually.
- Study notes: start here to map operand numbers and field names used in later switch statements; this file explains why later code refers to numeric operand kinds instead of hard-coded parser/printer logic.
