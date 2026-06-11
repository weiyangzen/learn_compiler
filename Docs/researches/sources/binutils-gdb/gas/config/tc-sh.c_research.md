# Research: sources/binutils-gdb/gas/config/tc-sh.c

Source group: `group-000200-d8a333fcb3e5`
Grouped report: `Docs/researches/groups/group-000200-d8a333fcb3e5_research.md`

## `sources/binutils-gdb/gas/config/tc-sh.c`
Purpose: GAS backend for Renesas/SuperH SH. It owns SH-specific pseudo-ops, option parsing, operand parsing, opcode selection, instruction encoding, relaxation, relocation/fixup application, ELF PIC/FDPIC handling, and DWARF/CFI target hooks.

Important symbols/configuration: `md_pseudo_table` wires `.big/.little/.uses/.uaword/...`; `sh_relax`, `sh_small`, `dont_adjust_reloc_32`, `allow_dollar_register_prefix`, `preset_target_arch`, `valid_arch`, `sh_fdpic`, and `target_big_endian` drive behavior. `md_relax_table` plus `build_relax`, `md_estimate_size_before_relax`, and `md_convert_frag` implement SH branch growth rules. `md_begin` builds the opcode hash from `sh_table` filtered by architecture compatibility.

Parsing/encoding pipeline: `parse_reg_without_prefix`, `parse_reg`, `parse_at`, `get_operand`, `get_operands`, and `get_specific` form a handwritten matcher from text operands into `sh_operand_info` plus global register slots (`reg_n`, `reg_m`, `reg_x`, `reg_y`, `reg_efg`, `reg_b`). `build_Mytes` encodes 16-bit and 32-bit instructions from nibble templates in `sh-opc.h`; `assemble_ppi` handles SH DSP parallel-processing encodings separately. `md_assemble` coordinates opcode lookup, operand parsing, relaxation setup, final emission, and `dwarf2_emit_insn`.

Dependencies/integration role: tightly coupled to GAS fragment/fixup APIs (`frag_more`, `frag_var`, `fix_new_exp`, `fix_new`), BFD relocation enums, SH opcode tables in `opcodes/sh-opc.h`, ELF SH flags in `elf/sh.h`, and DWARF helpers. `sh_frob_label`, `sh_flush_pending_output`, and `sh_frob_file` inject SH-only bookkeeping relocs (`CODE`, `DATA`, `LABEL`, `USES`, `COUNT`) so the linker can safely relax code and tracked function-address loads.

ELF/PIC path: `sh_parse_name` recognizes suffixes like `@GOT`, `@GOTOFF`, `@PLT`, TLS, and function-descriptor forms by encoding them as `O_PIC_reloc`. `sh_check_fixup` rewrites/validates complex expressions, sometimes mutating expression trees in place. `sh_cons_fix_new`, `sh_fix_adjustable`, `sh_elf_final_processing`, and `tc_gen_reloc` complete the ELF relocation policy.

Risks: large global-state parser/encoder with many implicit invariants; endianness-sensitive write paths; relaxation rewrites branch sequences in-place; PIC expression rewriting is subtle and abort-heavy on unexpected forms; `BFD_RELOC_SH_DISP20` handling is explicitly big-endian only in `md_apply_fix`; deprecated `@(sym,pc)` compatibility keeps surprising semantics alive.

Study notes: start with `md_assemble`, then trace into `find_cooked_opcode` -> operand parsers -> `get_specific` -> `build_Mytes`. For linker interaction, trace `build_relax`/`md_convert_frag`, then `md_apply_fix` and `tc_gen_reloc`. For ELF-specific behavior, keep `sh_parse_name` and `sh_check_fixup` side by side.
