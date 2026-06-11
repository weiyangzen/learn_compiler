# Research: sources/binutils-gdb/opcodes/microblaze-opcm.h

Source group: `group-000565-13b1c0951d5b`
Grouped report: `Docs/researches/groups/group-000565-13b1c0951d5b_research.md`

## `sources/binutils-gdb/opcodes/microblaze-opcm.h`
- Purpose: low-level shared MicroBlaze encoding header. It defines instruction enums, instruction classes, register IDs, field positions, and bit masks.
- Important symbols/configuration: `enum microblaze_instr`; `enum microblaze_instr_type`; special-register encodings such as `REG_MSR_MASK`, `REG_PC_MASK`, `REG_PVR_MASK`; operand field layout macros (`RD_LOW`, `RA_LOW`, `RB_LOW`, `IMM_LOW`) and masks (`RD_MASK`, `RA_MASK`, `RB_MASK`, `IMM_MASK`, `IMM5_MASK`, `IMM15_MASK`).
- Dependencies: none within the prompt; this is the base header consumed by `microblaze-opc.h` and downstream decode code.
- Integration role: acts as the ABI-like constant layer for both opcode-table construction and instruction-field extraction. Everything above it assumes these enum values and masks are stable.
- Risks: enum ordering is part of the effective contract for any consumer persisting or switching on `enum microblaze_instr`; special-register constants combine architectural meaning with encoded immediate values, so misuse can blur “decoded register identity” vs “raw field encoding”.
- Study notes: this file is the best entry point for understanding MicroBlaze bit layout before reading the opcode table or disassembler logic.
