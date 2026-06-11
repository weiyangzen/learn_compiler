# Research: sources/binutils-gdb/gas/config/tc-tic30.c

Source group: `group-000201-f2768fed6b28`
Grouped report: `Docs/researches/groups/group-000201-f2768fed6b28_research.md`

## `sources/binutils-gdb/gas/config/tc-tic30.c`
- Purpose: GAS backend for TI TMS320C30. It lexes a TI-style assembly syntax, parses ordinary and parallel instructions, encodes fixed 32-bit opcodes, and emits relocations/fixups for unresolved direct/immediate/PC-relative operands.
- Important symbols/configuration: hand-built lexical tables (`opcode_chars`, `operand_chars`, etc.) drive parsing; `operand` stores decoded direct/indirect/register/immediate forms; global `insn` and `p_insn` hold current single/parallel instruction state; `tic30_find_parallel_insn` rewrites `insn1 || insn2` into internal `q_*_*` form; `md_atof` converts host `float` to TMS320C30 short/long float encodings.
- Dependencies: depends on opcode/register/address-mode tables from `opcode/tic30.h` (`tic30_optab`, `tic30_paroptab`, `tic30_regtab`, `tic30_indaddr_tab`) and core GAS services like `expression`, `frag_more`, `fix_new_exp`, `number_to_chars_bigendian`.
- Integration role: `md_begin` builds four lookup hashes; `md_assemble` parses operands, chooses addressing mode, builds opcodes, and emits fixups; `md_apply_fix` scales relocation values by instruction size; `tc_gen_reloc` maps fixup size/PC-relativity to TIC30 relocation codes.
- Risks: heavy manual string parsing and mutable token slicing make error handling brittle. Parallel instruction support is complex and order-sensitive, especially the multiply/add packed forms and operand swapping. Immediate parsing heuristics distinguish labels from numbers using syntax clues (`0x`, `h`, decimal point), which may misclassify edge cases. Debug logging uses `vsprintf` into a fixed 100-byte buffer.
- Study notes: start from `tic30_operand`, then `md_assemble`’s addressing-mode branches. For parallel opcodes, the important path is `tic30_find_parallel_insn -> tic30_parallel_insn -> opcode finalization switch`. Relocation handling is simpler than SPU: fixups mostly patch direct/immediate fields in-place or defer to generic reloc generation.
