# Research: sources/bpf-next/tools/objtool/arch/loongarch/decode.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/loongarch/decode.c`
- Purpose: LoongArch backend for objtool instruction decoding, unwind/CFI bootstrap, relocation sizing, and synthetic NOP/RET emission.
- Important symbols: `arch_reg_name`, `arch_decode_instruction()`, the `decode_insn_reg*_*fomat()` helpers, `arch_jump_destination()`, `arch_initial_func_cfi_state()`, `arch_reloc_size()`, `arch_jump_table_sym_offset()`.
- Dependencies: LoongArch instruction layouts/opcodes from `asm/inst.h`, ORC register types from `asm/orc_types.h`, ELF relocation constants from local `arch/elf.h`, and core objtool structures/functions such as `find_func_containing()` and `struct stack_op`.
- Integration role: Produces `instruction.type`, `instruction.immediate`, and stack ops that the generic validator in `check.c` later uses to build CFI state, identify calls/jumps/returns, and locate switch tables.
- Risks: Decoder coverage is intentionally narrow. Unrecognized instructions remain `INSN_OTHER`; `arch_pc_relative_reloc()` is hardcoded false; `stptr.d ra,sp,0` is specially ignored; some dynamic `jirl` forms are treated as harmless and skipped, which could hide edge-case control-flow semantics.
- Study notes: Stack-state-relevant patterns are only SP/FP-centric. Frame-pointer detection is side-effectful: `addi.d sp,fp,imm` marks the containing function as `frame_pointer = true`.
