# Research: sources/binutils-gdb/opcodes/crx-opc.c

Source group: `group-000541-95400beaf2bc`
Grouped report: `Docs/researches/groups/group-000541-95400beaf2bc_research.md`

## `sources/binutils-gdb/opcodes/crx-opc.c`
Purpose: Static CRX ISA description. It defines the opcode table, register tables, operand metadata, trap names, and `cst4` constant remapping used by both assembler and disassembler logic.

Important symbols/configuration:
- `crx_instruction[]`: master instruction table of `inst` entries. Large macro families (`ARITH_BYTE_INST`, `ARITH_INST`, `SHIFT_INST`, `BRANCH_INST`, `CMPBR_INST`, `LD_REG_INST`, `ST_REG_INST`, `CSTBIT_INST`, etc.) generate dense encoding variants.
- `crx_regtab[]` and `crx_copregtab[]`: textual register maps for GPRs, user regs, config regs, coprocessor regs, and special coprocessor regs.
- `crx_optab[]`: operand catalog mapping operand enum -> bit width, internal argument kind (`arg_ic`, `arg_c`, `arg_r`, etc.), and flags like `OP_SIGNED`, `OP_SHIFT`, `OP_EVEN`, `OP_UPPER_64KB`, `OP_DISPU4`.
- `crx_traps[]`, `crx_cst4_map[]`, `crx_no_op_insn[]`, plus count constants such as `crx_num_opcodes`, `crx_num_regs`, `crx_num_copregs`, `crx_num_traps`, `crx_cst4_maps`.

Dependencies:
- `opcode/crx.h` supplies the enum values, struct layouts, operand identifiers, and instruction flag bits.
- `libiberty.h` and `symcat.h` support helper macros such as `ARRAY_SIZE`, `STRINGX`, and token concatenation.

Integration role:
- This is the authoritative encoding database for CRX. `crx-dis.c` consumes it for matching and formatting, and the assembler side likely shares the same structures.
- Macro-generated variants encode ABI/toolchain-relevant distinctions: operand size, relaxed branch forms, reverse operand ordering, incrementing load/store forms, register-list operations, coprocessor instructions.
- Table order matters because the disassembler performs a reverse linear search; later entries can intentionally shadow earlier ones.

Risks:
- Macro-heavy table construction is compact but hard to audit; a single macro bug replicates across many opcodes.
- Duplicate mnemonics with different encodings are common; decoding correctness depends on `match`, `match_bits`, and flag combinations being exact.
- `crx_cst4_map` has only 14 explicit entries visible here; any consumer must stay aligned with encoded domain assumptions.
- Register aliases (`ra`, `sp`, `ura`, `usp`) share numeric images with numbered registers, so consumers must distinguish display form vs raw encoding carefully.

Study notes:
- Read `crx_optab[]` alongside `crx-dis.c:make_argument`; that pairing explains how operand enums become bit slices and printed operands.
- The instruction macros encode the ISA taxonomy better than prose would: arithmetic, shifts, conditional branches, compare-and-branch, memory, bit ops, reglists, coprocessor, misc.
- `FMT_1`..`FMT_5`, `REVERSE_MATCH`, `RELAXABLE`, `CST4MAP`, `REG_LIST`, and displacement flags are the key control bits to track through the disassembler.
- The terminal `{NULL, 0, ...}` sentinel shows table consumers may scan until null mnemonic, even though counts are also exported.
