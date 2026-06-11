## `sources/binutils-gdb/opcodes/metag-dis.c`
- Purpose: table-driven disassembler for Meta instructions. It reads one 32-bit word, matches it against `metag_optab`, then formats operands/prefixes through an `encoding -> printer` dispatch table.
- Important symbols/configuration: `print_insn_metag`; size helpers `metag_get_set_size_bytes`, `metag_get_set_ext_size_bytes`, `metag_cond_set_size_bytes`; register lookup helpers (`lookup_reg_name`, `lookup_pair_reg_name`, `lookup_o2r`, `lookup_acf_name`); many `print_*` formatters for GP, FPU, DSP, cache, branch, and template-style instructions; `insn_printers[ENC_MAX]` is the central formatter map.
- Dependencies: heavily depends on `opcode/metag.h` for `metag_optab`, register/condition tables, masks, units, and template metadata; uses `disassemble_info` callbacks for memory reads, printing, and symbolic address rendering; uses `bfd_getl32` and `bfd_vma`.
- Integration role: this is the pretty-printer layer for Meta opcode metadata. Decode ownership is split: opcode classification lives in `metag_optab`, while this file reconstructs operand syntax, prefixes (`F`, `D...`, etc.), paired registers, post-increment forms, and PC-relative targets.
- Risks: opcode matching is a linear scan; no explicit unknown-instruction text is emitted when nothing matches, `print_insn_metag` still returns `4`; several buffer-building helpers assume truncation is harmless, but `lookup_reg_list` subtracts `snprintf`’s would-have-written length from `remaining`, which can underflow after truncation; some manual `strcpy`/`strcat` assembly in DSP/MMOV paths is size-sensitive.
- Study notes: the file is easiest to read by grouping printers by ISA subset: GP (`print_alu`, `print_shift`, `print_cmp`), memory (`print_get_set*`, `print_mget_mset`, `print_cache*`), FPU (`print_f*`), DSP (`print_d*`). The semantic decode mostly comes from bitfield extraction plus `template->meta_opcode/meta_mask/arg_type/encoding`.

## `sources/binutils-gdb/opcodes/microblaze-dis.c`
- Purpose: MicroBlaze disassembler and lightweight decode utility layer. It prints assembly, reconstructs extended immediates via preceding `imm`, and exposes helper APIs for opcode classification and branch-target computation.
- Important symbols/configuration: `read_insn_microblaze` performs endianness-aware fetch and linear opcode lookup; `print_insn_microblaze` formats operands by `op->inst_type`; `get_insn_microblaze`, `microblaze_decode_insn`, and `microblaze_get_target_address` provide reusable decode/analysis helpers; `struct string_buf` is a rotating scratch buffer for operand strings.
- Dependencies: depends on `microblaze_opc.h` for the opcode table and operand classifications, and on `microblaze-opcm.h` transitively for masks/enums; uses `disassemble_info` callbacks for memory, symbol lookup, and address printing.
- Integration role: this is both the objdump/gdb printer and a shared decode helper for other MicroBlaze consumers that need instruction identity, operand fields, delay-slot info, or computed branch/return targets.
- Risks: decode is a linear table search; `print_insn_microblaze` treats `inst == 0` as a read failure even though `0x00000000` is a valid word pattern, so an all-zero instruction cannot be cleanly disassembled here; `prev_insn_addr`/`prev_insn_vma` are static state, so extended-immediate handling is not reentrant/thread-safe and is sensitive to disassembly order/buffer boundaries.
- Study notes: operand printing is almost entirely data-driven from `inst_type`; the only real stateful behavior is `immfound`, which fuses a previous `imm` upper half with the current instruction for comments and target computation.

## `sources/binutils-gdb/opcodes/microblaze-dis.h`
- Purpose: public declarations for the MicroBlaze decode/disassembly helper functions implemented in `microblaze-dis.c`.
- Important symbols/configuration: declares `microblaze_decode_insn`, `microblaze_get_target_address`, and `get_insn_microblaze`; wrapped in `extern "C"` for C++ consumers.
- Dependencies: the declarations use `bool`, `enum microblaze_instr`, and `enum microblaze_instr_type`, but this header does not include the headers that define them.
- Integration role: intended as the small API surface for code that wants decode helpers without directly reaching into the disassembler implementation.
- Risks: include-order fragility is visible from the prompt alone; consumers must already have seen the enum and `bool` definitions or compilation will fail.
- Study notes: this is a thin interface header, not a self-contained one.

## `sources/binutils-gdb/opcodes/microblaze-opc.h`
- Purpose: central MicroBlaze opcode metadata source. It defines operand-kind constants, opcode masks, the `op_code_struct` schema, and the full `microblaze_opcodes` table used by the disassembler.
- Important symbols/configuration: `INST_TYPE_*` constants drive operand formatting; `INST_PC_OFFSET` vs `INST_NO_OFFSET` annotate immediate interpretation; `OPCODE_MASK_*` macros describe decode granularity; `MAX_OPCODES` sizes the table; `microblaze_opcodes[]` binds mnemonic, operand form, mask/match bits, instruction enum, semantic class, and delay-slot behavior.
- Dependencies: includes `microblaze-opcm.h` for instruction enums and field/register constants.
- Integration role: this is the single metadata backbone for MicroBlaze decode. `microblaze-dis.c` does a straight linear scan over this table and trusts its `inst_type`, `instr_type`, `delay_slots`, and masking information.
- Risks: this header defines storage (`microblaze_opcodes`, `register_prefix`, etc.) rather than only declaring it, so multi-translation-unit inclusion would create multiple-definition hazards unless build usage is tightly controlled; several pseudo-instruction aliases (`nop`, `la`, `not`, `sub`, etc.) appear after earlier real encodings, so a first-match linear decoder will typically print the canonical earlier opcode rather than the alias.
- Study notes: the table mixes real ISA instructions and assembler/disassembler aliases. For understanding decode behavior, ordering matters as much as mask specificity because lookup is first-match, not “best-match”.

## `sources/binutils-gdb/opcodes/microblaze-opcm.h`
- Purpose: low-level shared MicroBlaze encoding header. It defines instruction enums, instruction classes, register IDs, field positions, and bit masks.
- Important symbols/configuration: `enum microblaze_instr`; `enum microblaze_instr_type`; special-register encodings such as `REG_MSR_MASK`, `REG_PC_MASK`, `REG_PVR_MASK`; operand field layout macros (`RD_LOW`, `RA_LOW`, `RB_LOW`, `IMM_LOW`) and masks (`RD_MASK`, `RA_MASK`, `RB_MASK`, `IMM_MASK`, `IMM5_MASK`, `IMM15_MASK`).
- Dependencies: none within the prompt; this is the base header consumed by `microblaze-opc.h` and downstream decode code.
- Integration role: acts as the ABI-like constant layer for both opcode-table construction and instruction-field extraction. Everything above it assumes these enum values and masks are stable.
- Risks: enum ordering is part of the effective contract for any consumer persisting or switching on `enum microblaze_instr`; special-register constants combine architectural meaning with encoded immediate values, so misuse can blur “decoded register identity” vs “raw field encoding”.
- Study notes: this file is the best entry point for understanding MicroBlaze bit layout before reading the opcode table or disassembler logic.
