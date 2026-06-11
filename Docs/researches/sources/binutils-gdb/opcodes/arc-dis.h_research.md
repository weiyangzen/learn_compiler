# Research: sources/binutils-gdb/opcodes/arc-dis.h

Source group: `group-000536-faa9691368ea`
Grouped report: `Docs/researches/groups/group-000536-faa9691368ea_research.md`

## `sources/binutils-gdb/opcodes/arc-dis.h`
- Purpose: public ARC disassembler-side ABI for consumers that want structured decode results instead of just text output.
- Important symbols: enums `arc_ldst_writeback_mode`, `arc_ldst_data_size`, `arc_condition_code`, `arc_operand_kind`; structs `arc_insn_operand` and `arc_instruction`; function `arc_insn_decode`.
- Dependencies: relies on `bfd_vma`, `bool`, `insn_class_t`, `MAX_INSN_ARGS`, `disassemble_info`, and `disassembler_ftype`, which come from included transitive headers in implementation-side code.
- Integration role: bridges `arc-dis.c` internal decode state into a reusable, higher-level description of one instruction, including operands, control-flow classification, delay slot presence, writeback mode, and LIMM state.
- Risks: `struct arc_instruction.length` is documented as “without LIMM”, matching `arc-dis.c`; callers must not assume full byte span. Comments warn that displayed operand count may differ from the architecturally encoded count because fake operands and elided zero offsets are removed. ABI consumers depend on enum numeric stability.
- Study notes: this header documents the semantic contract more clearly than the implementation. The note about explicit vs encoded operands is important if building analysis tools on top of `arc_insn_decode`.
