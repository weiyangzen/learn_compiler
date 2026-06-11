# Research: sources/binutils-gdb/gas/config/tc-m68hc11.c

Source group: `group-000186-9f7ff4a9cef5`
Grouped report: `Docs/researches/groups/group-000186-9f7ff4a9cef5_research.md`

## `sources/binutils-gdb/gas/config/tc-m68hc11.c`
- GAS backend for Motorola 68HC11, 68HC12, 68HCS12, and XGATE. It combines opcode-table construction, operand parsing, code emission, branch/indexed relaxation, fixup/reloc emission, and ELF flag control.
- Major configuration/state: `current_architecture`, `default_cpu`, `elf_flags`, branch/direct-mode policy flags, opcode statistics flags, and the opcode lookup structures `m68hc11_hash`, `m68hc11_sorted_opcodes`, and `m68hc11_opcode_defs`. `md_parse_option` selects CPU family and ABI/ELF feature bits.
- `md_begin` builds a writable filtered/sorted opcode set from `opcode/m68hc11.h`, duplicates certain branch forms and aliases (`cpd/cmpd`, etc.), then hashes each mnemonic to grouped mode metadata. This preprocessing is central to all later operand matching.
- Operand parsing is hand-written and architecture-aware. `get_operand` recognizes immediate modifiers `%hi/%lo/%page/%addr`, direct `*`, relative `.+/-`, register/indexed/address-indirect forms, 68HC12 pre/post inc-dec, PC-relative indexed addressing, and XGATE register/immediate forms. `find` and `find_opcode` progressively match parsed operands against the grouped opcode metadata.
- Emission is split between classic HC11/HC12 (`build_insn`, `build_jump_insn`, `build_dbranch_insn`, `build_indexed_byte`, `build_reg_mode`) and XGATE (`build_insn_xg`, plus many opcode-specific cases embedded directly in `md_assemble`). Fixup helpers `fixup8`, `fixup16`, `fixup24`, and `fixup8_xg` choose both encoding width and relocation kind.
- Relaxation is substantial. `md_relax_table`, `m68hc11_relax_frag`, `md_estimate_size_before_relax`, and `md_convert_frag` widen short branches into jumps/JSRs, invert conditional branches into skip+jump sequences, upgrade HC12 conditional branches to long forms, and choose 5/9/16-bit indexed displacement encodings.
- Relocation integration covers both ordinary ELF relocations and linker-relax markers: `tc_gen_reloc`, `tc_m68hc11_force_relocation`, `tc_m68hc11_fix_adjustable`, `md_apply_fix`, and `m68hc11_elf_final_processing`.
- Pseudo-ops are also target-meaningful: `.relax`, `.mode`, `.far`, `.interrupt`, `.nobankwarning`, plus MRI compatibility pseudos.
- Dependencies: GAS/BFD core, `opcode/m68hc11.h`, DWARF2 line tracking, and ELF M68HC11 relocation/flag definitions.
- Risks: parsing and matching are deeply stateful and architecture-branchy; many special cases are encoded with opcode bit tests and manual byte rewrites; XGATE support is partially inline rather than table-driven; and S12X `movb/movw` fallback handling is explicitly noted as a workaround for unsupported mode-table combinations.
- Study notes: start with `md_begin` table construction, then `get_operand` and `find_opcode`, then the relax/fixup pipeline. Those three regions explain most behavior.
