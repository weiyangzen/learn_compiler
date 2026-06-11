# Research: sources/binutils-gdb/gas/config/tc-d10v.c

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-d10v.c`
- Purpose: GAS backend for Mitsubishi D10V, centered on parsing D10V operands and packing short VLIW subinstructions into 32-bit containers while also supporting long forms.
- Important symbols/config: `Optimizing` (`-O`), `flag_warn_suppress_instructionswap`, `flag_allow_gstabs_packing`, `etype` packing state, opcode hash `d10v_hash`, two-entry rotating `FixUps` buffers, and the `AT_WORD_P` / `@word` encoding path.
- Dependencies/integration: relies on `opcode/d10v.h` operand/opcode tables, GAS globals like `input_line_pointer`, frag/fixup APIs, `dwarf2_emit_insn`, and BFD D10V relocation codes. `md_begin`, `md_assemble`, `md_apply_fix`, `tc_gen_reloc`, `d10v_cleanup`, and pseudo-op `.word` are the main GAS hooks.
- Core behavior: `get_operands` handles registers, `@(...)` forms, post-inc/dec, legacy `#` immediates, and `expr@word`. `find_opcode` resolves overloaded mnemonics against operand patterns and fake opcodes. `parallel_ok`, `check_resource_conflict`, `write_1_short`, and `write_2_short` enforce/emit VLIW packing. `md_apply_fix` decodes overloaded operand bits embedded into `fx_r_type` (`2048/1024/4096`) and patches container-relative relocations.
- Risks/study notes: very stateful parser/emitter with global pending instruction state (`prev_opcode`, `etype`, rotating fixup buffers); heavy mutation of `input_line_pointer`; register-vs-symbol ambiguity is repaired late; fake-opcode size selection computes tentative addresses by walking frags, which is brittle; relocation metadata piggybacks on integer bit flags rather than a structured type.
