# Research: sources/binutils-gdb/gas/config/tc-loongarch.c

Source group: `group-000185-b03b2e8a6237`
Grouped report: `Docs/researches/groups/group-000185-b03b2e8a6237_research.md`

## `sources/binutils-gdb/gas/config/tc-loongarch.c`
- Purpose: full-featured LoongArch GAS backend handling opcode matching, macro expansion, register/ABI option setup, relaxation-aware branch/alignment generation, extensive relocation synthesis, TLS handling, and DWARF/CFA integration.
- Important symbols/configuration:
  - `loongarch_cl_insn` is the core per-instruction object: parsed args, matched opcode, reloc list, relax metadata, binary encoding, emitted fixups, and macro-expansion flags.
  - Global option state is driven through `LARCH_opts`; `loongarch_after_parse_args` initializes ABI defaults, enabled ISA subsets, and register alias hash tables.
  - Relax constants `RELAX_BRANCH_16/21/26` encode branch-frag subtypes; alignment handling uses `align_hash` and per-section `.Lla-relax-align` symbols.
- Key subsystems:
  - Option parsing: ABI/float ABI, addressing model toggles, relax/norelax, thin add/sub, ignore-start-align.
  - Opcode matching: `get_loongarch_opcode` walks enabled ASE tables and uses `loongarch_foreach_args` with `loongarch_args_parser_can_match_arg_helper` to parse operands, immediates, labels, reloc pseudo-syntax, and register aliases.
  - Macro expansion: `loongarch_assemble_INSNs` supports semicolon-separated expansions, internal labels, `pcadd_hi`/`pcadd_lo12` pairing labels, and helper-generated expansions like `li.w`/`li.d`.
  - Fixup/reloc emission: `append_fixp_and_insn`, `loongarch_force_relocation`, `md_apply_fix`, `tc_gen_reloc`, `loongarch_md_finish`, plus uleb128 relocation insertion for relaxation-safe debug data.
  - Relaxation: relaxable branches are emitted pessimistically and converted later by `loongarch_relax_frag`, `loongarch_convert_frag_branch`; `.align` in code sections can become `R_LARCH_ALIGN`-based relaxable padding via `loongarch_frag_align_code` and `loongarch_convert_frag_align`.
  - Debug/CFI: `loongarch_cfi_frame_initial_instructions`, register-to-DWARF conversion, `loongarch_pre_output_hook` emits `BFD_RELOC_LARCH_CFA` fixups for relaxed CFA advances.
- Dependencies: LoongArch lexer/opcode/BFD helpers, ELF flag definitions, GAS frags/fixups, DWARF frame generation, hash tables, and many relocation constants from `bfd/elfxx-loongarch.h`.
- Integration role: this backend is deeply relaxation-aware and pushes many address computations to the linker. It owns both user-facing assembly syntax and back-end relocation policy for code, TLS, alignment, CFA, and uleb128 debug expressions.
- Risks:
  - High complexity around relaxation and relocation rewriting, especially in `md_apply_fix`, which clones fixups and rewrites generic relocs into LoongArch-specific ADD/SUB/PCREL forms.
  - Macro expansion state (`expand_from_macro`, `pcadd_hi`) affects warning suppression and relax reloc emission.
  - Some helpers hard-fail on unsupported patterns rather than degrading gracefully.
  - Correctness depends on consistent section/frag boundaries; the code deliberately forces new frags after relaxable constructs to avoid stale static offsets.
- Study notes: the highest-value reading order is `loongarch_after_parse_args` -> operand parser helper -> `get_loongarch_opcode` -> `loongarch_assemble_INSNs` -> `append_fixp_and_insn` -> `md_apply_fix` -> relaxation/alignment conversion functions. This file is the main logic center for the target.
