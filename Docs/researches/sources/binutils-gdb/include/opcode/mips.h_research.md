# Research: sources/binutils-gdb/include/opcode/mips.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/mips.h`
- Central MIPS opcode metadata header for GAS/GDB/binutils: instruction field masks, operand type system, opcode table schema, ISA/ASE/chip membership logic, and separate operand grammars for MIPS, MIPS16, and microMIPS.
- Important symbols: `enum mips_operand_type`, `enum mips_reg_operand_type`, operand descriptor structs (`mips_int_operand`, `mips_reg_operand`, `mips_pcrel_operand`, etc.), `struct mips_opcode`, macro-enum IDs for pseudo/macros, and large `args` DSL comments that define assembler/disassembler operand syntax.
- Inline helpers are integration-critical: `mips_insert_operand`, `mips_extract_operand`, `mips_signed_operand`, `mips_decode_int_operand`, `mips_decode_pcrel_operand`, `cpu_is_member`, `isa_is_member`, `opcode_is_member`. These are the semantic core for encoding/decoding and instruction availability filtering.
- Dependencies: `bfd.h` for `bfd_vma`; extern tables/functions (`mips_builtin_opcodes`, `decode_mips_operand`, `decode_mips16_operand`, `decode_micromips_operand`) are defined elsewhere and consume the schemas here.
- Configuration surface is large: `pinfo`/`pinfo2` hazard flags, ISA inclusion/exclusion masks, ASE feature bits, CPU IDs, and special opcode tables for legacy and compressed encodings.
- Risks: the operand-argument mini-language is dense and order-sensitive; `opcode_is_member` treats ISA, ASE, and CPU-extension matches as alternative membership paths after exclusions; inline bit math assumes operand sizes/shifts stay within safe widths; macro IDs and overloaded mnemonic ordering matter for correct assembly choice.
- Study notes: read this as a data model, not just constants. Start with `struct mips_opcode` + operand structs, then the ISA/ASE gating helpers, then the three syntax DSL blocks.
