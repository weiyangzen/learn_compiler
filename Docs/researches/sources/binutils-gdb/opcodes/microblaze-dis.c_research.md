# Research: sources/binutils-gdb/opcodes/microblaze-dis.c

Source group: `group-000565-13b1c0951d5b`
Grouped report: `Docs/researches/groups/group-000565-13b1c0951d5b_research.md`

## `sources/binutils-gdb/opcodes/microblaze-dis.c`
- Purpose: MicroBlaze disassembler and lightweight decode utility layer. It prints assembly, reconstructs extended immediates via preceding `imm`, and exposes helper APIs for opcode classification and branch-target computation.
- Important symbols/configuration: `read_insn_microblaze` performs endianness-aware fetch and linear opcode lookup; `print_insn_microblaze` formats operands by `op->inst_type`; `get_insn_microblaze`, `microblaze_decode_insn`, and `microblaze_get_target_address` provide reusable decode/analysis helpers; `struct string_buf` is a rotating scratch buffer for operand strings.
- Dependencies: depends on `microblaze_opc.h` for the opcode table and operand classifications, and on `microblaze-opcm.h` transitively for masks/enums; uses `disassemble_info` callbacks for memory, symbol lookup, and address printing.
- Integration role: this is both the objdump/gdb printer and a shared decode helper for other MicroBlaze consumers that need instruction identity, operand fields, delay-slot info, or computed branch/return targets.
- Risks: decode is a linear table search; `print_insn_microblaze` treats `inst == 0` as a read failure even though `0x00000000` is a valid word pattern, so an all-zero instruction cannot be cleanly disassembled here; `prev_insn_addr`/`prev_insn_vma` are static state, so extended-immediate handling is not reentrant/thread-safe and is sensitive to disassembly order/buffer boundaries.
- Study notes: operand printing is almost entirely data-driven from `inst_type`; the only real stateful behavior is `immfound`, which fuses a previous `imm` upper half with the current instruction for comments and target computation.
