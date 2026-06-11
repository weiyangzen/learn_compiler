# Research: sources/binutils-gdb/opcodes/micromips-opc.c

Source group: `group-000566-32f01e447954`
Grouped report: `Docs/researches/groups/group-000566-32f01e447954_research.md`

## `sources/binutils-gdb/opcodes/micromips-opc.c`

Purpose: this is the microMIPS opcode/operand definition file for GNU opcodes. It does two things: `decode_micromips_operand` maps operand syntax characters in opcode argument strings to `mips_operand` descriptors, and `micromips_opcodes[]` declares the actual instruction table used by assembler/disassembler code.

Important symbols/configuration:
- Small mapping tables like `reg_m16_map`, `reg_mn_map`, `reg_q_map`, `int_b_map`, `int_c_map` encode compressed-register banks and non-linear immediate spaces used by microMIPS encodings.
- `decode_micromips_operand(const char *p)` is the operand grammar entry point. It interprets prefixes like `m`, `+`, and single-character operands and builds descriptors through macros from `mips-formats.h` such as `REG`, `MAPPED_REG`, `INT_ADJ`, `BRANCH`, `SPECIAL`, `JALX`.
- The many `#define` aliases (`UBD`, `CBD`, `NODS`, `WR_1`, `RD_sp`, `I1`, `I3`, `D32`, `MSA`, `EVA`, etc.) are readability shorthands for instruction metadata fields stored in `struct mips_opcode`.
- `micromips_opcodes[]` is order-sensitive. Comments explicitly note that some aliases/macros must appear before or after real encodings so the disassembler/assembler picks the intended form.
- `bfd_micromips_num_opcodes` exports the table size for consumers.

Dependencies:
- `opcode/mips.h` supplies operand/opcode structures, ISA/ASE flags, opcode metadata bits, and the macro opcodes like `M_LI`, `M_MOVE`, etc.
- `mips-formats.h` supplies the operand-construction DSL.
- `mips-dis.c` visibly consumes `micromips_opcodes`, `bfd_micromips_num_opcodes`, and `decode_micromips_operand`.

Integration role:
- This file is the microMIPS-specific half of the MIPS opcode database. `mips-dis.c` uses it to match 16-bit vs 32-bit microMIPS instructions, validate operands, print aliases, classify branches, and render arguments.
- The table covers base ISA, 64-bit forms, EVA, MT, DSP/DSPR2, virtualization, XPA, and large MSA coverage, so it is effectively the authoritative encoded instruction catalog for microMIPS within opcodes.

Risks:
- Highly table-driven and manually maintained; ordering bugs can silently change which mnemonic or alias is emitted.
- Operand strings are a compact private language; changing one character in `args` or in `decode_micromips_operand` can break many instructions.
- Mapping arrays and bit widths must stay synchronized with macro assertions and encoding sizes.
- Mixed real instructions and `INSN_MACRO` pseudo-ops make behavior depend on both consumers and selection order.

Study notes:
- Read `decode_micromips_operand` first to understand operand letters used in the table.
- Then study a few representative table rows: alias pairs (`nop`, `move`), compact branches (`bc`, `beqzc`, `jrc`), load/store compressed forms (`lw`, `sw`, `lwm`, `swm`), and MSA entries using `+` operands.
- The comments around branch/jump placement are important because they explain why the table is not merely declarative data.
