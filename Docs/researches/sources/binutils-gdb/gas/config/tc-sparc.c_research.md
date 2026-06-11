# Research: sources/binutils-gdb/gas/config/tc-sparc.c

Source group: `group-000200-d8a333fcb3e5`
Grouped report: `Docs/researches/groups/group-000200-d8a333fcb3e5_research.md`

## `sources/binutils-gdb/gas/config/tc-sparc.c`
Purpose: GAS backend for SPARC. It covers architecture/ABI selection, pseudo-ops, instruction parsing, synthetic-instruction expansion, relocation generation/application, alignment enforcement, PIC/TLS handling, and ELF symbol-table adjustments.

Important symbols/configuration: architecture state lives in `default_arch`, `max_architecture`, `current_architecture`, `sparc_arch_size`, `sparc_memory_model`, `hwcap_allowed`, `hwcap_seen`, `sparc_pic_code`, `sparc_relax`, `enforce_aligned_data`, `target_little_endian_data`, and `no_undeclared_regs`. `sparc_arch_table` maps `-A`/`-xarch` names to opcode architecture, word size, and hwcap allowances. `md_pseudo_table` installs SPARC directives like `.reserve`, `.common`, `.nword`, `.register`, and unaligned-data forms.

Parsing/encoding pipeline: `md_begin` builds opcode and `%`-entity lookup tables, including native-width aliases (`ldn`, `stn`, etc.) and `%hi/%lo/...` pseudo-ops. `sparc_ip` is the core parser: it walks `sparc_opcode.args`, interprets the opcode-table mini-language, parses registers/immediates/ASI/privileged regs, enforces architecture and hardware-capability constraints, and prepares `the_insn`. `md_assemble` adds delay-slot checks, inserts compatibility NOPs, and dispatches synthetic expansions for `set`, `setsw`, `setx`, and special `fdiv` handling.

Dependencies/integration role: depends on `opcode/sparc.h` for opcode tables/encodings, `elf/sparc.h` for relocation and ELF flags, BFD fixup/reloc APIs, and DWARF helpers. `output_insn` emits 32-bit instructions and creates fixups. `md_apply_fix` resolves non-symbolic relocations into instruction fields and includes a call-relaxation optimization that can rewrite `call` into `ba`/`bpa`. `tc_gen_reloc` maps internal fixups to exported ELF relocations, including PIC GOT/PLT rewrites and `R_SPARC_OLO10` expansion into two relocs.

Assembler directives and symbol semantics: `.reserve`/`.common` build BSS/common symbols manually; `.register` creates STT_REGISTER ELF symbols and tracks `%g2/%g3/%g6/%g7` declarations; `sparc_adjust_symtab` repairs their section classification. `sparc_cons` plus `cons_fix_new_sparc` recognize `%r_disp*`, `%r_plt*`, and `%r_tls_dtpoff*` in data directives and choose aligned/unaligned or reversed-endian relocations.

Risks: `sparc_ip` is large, table-driven, and easy to regress because correctness depends on opcode argument strings, relocation side effects, and architecture masks all agreeing. Instruction endianness and data endianness are intentionally different on some targets. PIC relocation conversion in `tc_gen_reloc` must stay parallel with `tc_fix_adjustable` in the header. Synthetic `setx` logic has many constant-folding branches and warning-only edge cases.

Study notes: trace `md_parse_option`/`init_default_arch` first, then `md_begin`, then `sparc_ip`. After parsing, the most important path is `output_insn` -> `md_apply_fix` -> `tc_gen_reloc`. For ABI details, inspect `.register`, `sparc_adjust_symtab`, and `sparc_elf_final_processing`.
