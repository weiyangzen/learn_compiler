# Research: sources/binutils-gdb/gas/config/tc-mmix.c

Source group: `group-000190-1ff4957f0655`
Grouped report: `Docs/researches/groups/group-000190-1ff4957f0655_research.md`

## `sources/binutils-gdb/gas/config/tc-mmix.c`
- Purpose: full GAS backend for MMIX, covering opcode parsing, mmixal-compatibility preprocessing, pseudo-ops, frag relaxation, GREG/global-register allocation, relocation emission, symbol prefixing, and final file fixups.
- Important symbols/configuration: global mode flags such as `mmix_gnu_syntax`, `expand_op`, `warn_on_expansion`, `merge_gregs`, `allocate_undefined_gregs_in_linker`, `predefined_syms`, `equated_spec_regs`, `pushj_stubs`; long options in `md_longopts`; relaxation state machine via `STATE_*`, `ENCODE_RELAX`, and `mmix_relax_table`; per-assembly state such as `pending_label`, `current_fb_label`, `last_alignment`, `want_unaligned`, `lowest_text_loc`, `lowest_data_loc`, `doing_bspec`.
- Core implementation areas:
  - Parsing/assembly: `md_assemble`, `get_operands`, `get_putget_operands`, `get_spec_regno`, `mmix_assemble_return_nonzero`.
  - Syntax compatibility: `mmix_handle_mmixal`, `mmix_fb_label`, prefix handling with `s_prefix` / `mmix_prefix_name`.
  - Pseudos: `.greg`, `.bspec`, `.espec`, `.local`, `LOC`, `BYTE`, `WYDE/TETRA/OCTA`.
  - Relaxation/fixups: `md_estimate_size_before_relax`, `md_convert_frag`, `md_apply_fix`, `mmix_md_relax_frag`, `mmix_force_relocation`, `md_pcrel_from_section`.
  - Finalization: `mmix_md_finish`, `mmix_frob_file`, `mmix_adjust_symtab`, predefined-name injection.
- Dependencies/integration: depends on GAS core (`as.h`, `subsegs.h`, frags/fixups/symbols), BFD ELF relocation types from `elf/mmix.h`, opcode tables from `opcode/mmix.h`, DWARF via `dwarf2dbg.h`, and obstacks for persistent rewritten symbol names. The backend also creates/removes special sections like MMIX register-content sections and BSPEC sections.
- Risks:
  - Very stateful parser with many global flags and line-pointer rewrites; mmixal compatibility is explicitly “ugly” and brittle.
  - Manual instruction byte patching and relocation-specific opcode mutation make correctness sensitive to operand class and byte position.
  - GREG merging/allocation is nontrivial and partly deferred to finalization/linker decisions; unresolved cases can silently become linker work depending on options.
  - `LOC`/alignment handling mixes logical section placement with emitted contents and linker-visible start symbols, so off-by-one/alignment regressions are plausible.
- Study notes: start with `md_assemble`, then trace the relax path (`frag_var` -> `md_estimate_size_before_relax` -> `md_convert_frag` -> `md_apply_fix`/`tc_gen_reloc`). Separately study mmixal preprocessing in `mmix_handle_mmixal`, because many parser behaviors only make sense after its rewrites.
