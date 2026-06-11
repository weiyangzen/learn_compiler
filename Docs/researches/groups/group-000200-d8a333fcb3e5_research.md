## `sources/binutils-gdb/gas/config/tc-sh.c`
Purpose: GAS backend for Renesas/SuperH SH. It owns SH-specific pseudo-ops, option parsing, operand parsing, opcode selection, instruction encoding, relaxation, relocation/fixup application, ELF PIC/FDPIC handling, and DWARF/CFI target hooks.

Important symbols/configuration: `md_pseudo_table` wires `.big/.little/.uses/.uaword/...`; `sh_relax`, `sh_small`, `dont_adjust_reloc_32`, `allow_dollar_register_prefix`, `preset_target_arch`, `valid_arch`, `sh_fdpic`, and `target_big_endian` drive behavior. `md_relax_table` plus `build_relax`, `md_estimate_size_before_relax`, and `md_convert_frag` implement SH branch growth rules. `md_begin` builds the opcode hash from `sh_table` filtered by architecture compatibility.

Parsing/encoding pipeline: `parse_reg_without_prefix`, `parse_reg`, `parse_at`, `get_operand`, `get_operands`, and `get_specific` form a handwritten matcher from text operands into `sh_operand_info` plus global register slots (`reg_n`, `reg_m`, `reg_x`, `reg_y`, `reg_efg`, `reg_b`). `build_Mytes` encodes 16-bit and 32-bit instructions from nibble templates in `sh-opc.h`; `assemble_ppi` handles SH DSP parallel-processing encodings separately. `md_assemble` coordinates opcode lookup, operand parsing, relaxation setup, final emission, and `dwarf2_emit_insn`.

Dependencies/integration role: tightly coupled to GAS fragment/fixup APIs (`frag_more`, `frag_var`, `fix_new_exp`, `fix_new`), BFD relocation enums, SH opcode tables in `opcodes/sh-opc.h`, ELF SH flags in `elf/sh.h`, and DWARF helpers. `sh_frob_label`, `sh_flush_pending_output`, and `sh_frob_file` inject SH-only bookkeeping relocs (`CODE`, `DATA`, `LABEL`, `USES`, `COUNT`) so the linker can safely relax code and tracked function-address loads.

ELF/PIC path: `sh_parse_name` recognizes suffixes like `@GOT`, `@GOTOFF`, `@PLT`, TLS, and function-descriptor forms by encoding them as `O_PIC_reloc`. `sh_check_fixup` rewrites/validates complex expressions, sometimes mutating expression trees in place. `sh_cons_fix_new`, `sh_fix_adjustable`, `sh_elf_final_processing`, and `tc_gen_reloc` complete the ELF relocation policy.

Risks: large global-state parser/encoder with many implicit invariants; endianness-sensitive write paths; relaxation rewrites branch sequences in-place; PIC expression rewriting is subtle and abort-heavy on unexpected forms; `BFD_RELOC_SH_DISP20` handling is explicitly big-endian only in `md_apply_fix`; deprecated `@(sym,pc)` compatibility keeps surprising semantics alive.

Study notes: start with `md_assemble`, then trace into `find_cooked_opcode` -> operand parsers -> `get_specific` -> `build_Mytes`. For linker interaction, trace `build_relax`/`md_convert_frag`, then `md_apply_fix` and `tc_gen_reloc`. For ELF-specific behavior, keep `sh_parse_name` and `sh_check_fixup` side by side.

## `sources/binutils-gdb/gas/config/tc-sh.h`
Purpose: target contract header that binds generic GAS hooks to the SH backend implementation in `tc-sh.c`.

Important symbols/configuration: sets `TARGET_ARCH` to `bfd_arch_sh`, exposes `sh_relax`/`sh_small`, forces alignment checks through `md_cons_align`, and enables SH-specific expression optimization under ELF via `md_optimize_expr`. `HANDLE_ALIGN`, `TC_FORCE_RELOCATION`, `SWITCH_TABLE`, `MD_PCREL_FROM_SECTION`, and `TC_FX_SIZE_SLACK` define how generic GAS should treat SH fragments and fixups.

Integration role: declares per-section SH state with `TC_SEGMENT_INFO_TYPE`, routes label/data flush hooks via `tc_frob_label` and `md_flush_pending_output`, and installs `sh_frob_file` before final fixup adjustment. COFF and ELF are split with distinct target-format logic, relocation-adjustability policy, and section-alignment behavior.

ELF-specific surface: `GLOBAL_OFFSET_TABLE_NAME`, `TC_RELOC_GLOBAL_OFFSET_TABLE`, `tc_fix_adjustable`, `md_parse_name`, `TC_CONS_FIX_NEW`, `O_PIC_reloc`, and DWARF register/CFA hooks are all defined here. `TARGET_FORMAT` varies by OS target and endianness, and `elf_tc_final_processing` is delegated to `sh_elf_final_processing`.

Risks: this file is macro-dense and correctness depends on staying exactly aligned with `tc-sh.c` behavior. `SWITCH_TABLE`, `TC_FORCE_RELOCATION_*`, and `tc_fix_adjustable` encode relocation policy in preprocessor form; if they drift from `md_apply_fix` or `tc_gen_reloc`, linker-visible behavior breaks subtly.

Study notes: read this as the map of what generic GAS expects from SH. Most interesting macros point directly to the critical routines in `tc-sh.c`, so it is a useful index before reading implementation.

## `sources/binutils-gdb/gas/config/tc-sparc.c`
Purpose: GAS backend for SPARC. It covers architecture/ABI selection, pseudo-ops, instruction parsing, synthetic-instruction expansion, relocation generation/application, alignment enforcement, PIC/TLS handling, and ELF symbol-table adjustments.

Important symbols/configuration: architecture state lives in `default_arch`, `max_architecture`, `current_architecture`, `sparc_arch_size`, `sparc_memory_model`, `hwcap_allowed`, `hwcap_seen`, `sparc_pic_code`, `sparc_relax`, `enforce_aligned_data`, `target_little_endian_data`, and `no_undeclared_regs`. `sparc_arch_table` maps `-A`/`-xarch` names to opcode architecture, word size, and hwcap allowances. `md_pseudo_table` installs SPARC directives like `.reserve`, `.common`, `.nword`, `.register`, and unaligned-data forms.

Parsing/encoding pipeline: `md_begin` builds opcode and `%`-entity lookup tables, including native-width aliases (`ldn`, `stn`, etc.) and `%hi/%lo/...` pseudo-ops. `sparc_ip` is the core parser: it walks `sparc_opcode.args`, interprets the opcode-table mini-language, parses registers/immediates/ASI/privileged regs, enforces architecture and hardware-capability constraints, and prepares `the_insn`. `md_assemble` adds delay-slot checks, inserts compatibility NOPs, and dispatches synthetic expansions for `set`, `setsw`, `setx`, and special `fdiv` handling.

Dependencies/integration role: depends on `opcode/sparc.h` for opcode tables/encodings, `elf/sparc.h` for relocation and ELF flags, BFD fixup/reloc APIs, and DWARF helpers. `output_insn` emits 32-bit instructions and creates fixups. `md_apply_fix` resolves non-symbolic relocations into instruction fields and includes a call-relaxation optimization that can rewrite `call` into `ba`/`bpa`. `tc_gen_reloc` maps internal fixups to exported ELF relocations, including PIC GOT/PLT rewrites and `R_SPARC_OLO10` expansion into two relocs.

Assembler directives and symbol semantics: `.reserve`/`.common` build BSS/common symbols manually; `.register` creates STT_REGISTER ELF symbols and tracks `%g2/%g3/%g6/%g7` declarations; `sparc_adjust_symtab` repairs their section classification. `sparc_cons` plus `cons_fix_new_sparc` recognize `%r_disp*`, `%r_plt*`, and `%r_tls_dtpoff*` in data directives and choose aligned/unaligned or reversed-endian relocations.

Risks: `sparc_ip` is large, table-driven, and easy to regress because correctness depends on opcode argument strings, relocation side effects, and architecture masks all agreeing. Instruction endianness and data endianness are intentionally different on some targets. PIC relocation conversion in `tc_gen_reloc` must stay parallel with `tc_fix_adjustable` in the header. Synthetic `setx` logic has many constant-folding branches and warning-only edge cases.

Study notes: trace `md_parse_option`/`init_default_arch` first, then `md_begin`, then `sparc_ip`. After parsing, the most important path is `output_insn` -> `md_apply_fix` -> `tc_gen_reloc`. For ABI details, inspect `.register`, `sparc_adjust_symtab`, and `sparc_elf_final_processing`.

## `sources/binutils-gdb/gas/config/tc-sparc.h`
Purpose: macro/configuration header that plugs SPARC behavior into generic GAS.

Important symbols/configuration: sets `TARGET_ARCH`, `TARGET_MACH`, and `TARGET_FORMAT`; forces `SPARC_BIENDIAN`; marks relocation expansion as possible with `MAX_RELOC_EXPANSION 2`; and redirects alignment handling to `sparc_cons_align`/`sparc_handle_align`. `LISTING_HEADER`, DWARF defaults, and `sparc_cie_data_alignment` integration are also defined here.

Integration role: `tc_fix_adjustable` encodes SPARC PIC/TLS relocation-preservation policy, `tc_adjust_symtab` invokes `sparc_adjust_symtab`, and `elf_tc_final_processing`/`md_finish` route final ELF/object-attribute work to `tc-sparc.c`. `TC_PARSE_CONS_EXPRESSION` and `TC_CONS_FIX_NEW` install SPARC-specific `%r_*` constant parsing and reloc creation. `TC_FIX_DATA_*` reserves `tc_fix_data` for secondary addends such as `R_SPARC_OLO10`.

Risks: this header contains several policy macros that must remain synchronized with implementation logic in `tc_gen_reloc` and `md_apply_fix`, especially `tc_fix_adjustable` and the cons/fixup hooks. `md_convert_frag` and `md_estimate_size_before_relax` are intentionally fatal, so SPARC relies on custom behavior rather than generic relaxation hooks.

Study notes: use this file as the contract index for `tc-sparc.c`. The most consequential pieces are the PIC-adjustability rules, cons parsing hooks, and DWARF/CFI integration points.
