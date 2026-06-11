## `sources/binutils-gdb/gas/config/tc-mips.h`
- Purpose: target hook header that wires GAS’s generic assembler pipeline to the MIPS backend in `tc-mips.c`; it is mostly policy/configuration plus declarations for MIPS-specific lifecycle, relocation, DWARF, and symbol handling.
- Important configuration: defaults to big-endian unless overridden; sets `TARGET_ARCH` to `bfd_arch_mips`; enables reloc expansion (`RELOC_EXPANSION_POSSIBLE`, `MAX_RELOC_EXPANSION 3`), local numeric labels, working `.word`, repeatable cons expressions, and target-sized addresses via `TC_ADDRESS_BYTES`.
- Important symbols/hooks: `mips_relax_frag`, `mips_target_format`, `mips_after_parse_args`, `mips_define_label`, `mips_frob_file*`, `mips_fix_adjustable`, `mips_force_relocation*`, `mips_elf_final_processing`, `mips_md_finish`, `mips_emit_delays`, `mips_cfi_frame_initial_instructions`, `tc_mips_regname_to_dw2regnum`, and object-attribute conversion via `mips_convert_symbolic_attribute`.
- Dependencies/integration: tied to BFD architecture/flavor decisions, ELF/ECOFF/IRIX conditionals, DWARF2 CFI generation, and GAS fragment/fixup hooks. `struct mips_segment_info` and `TC_SYMFIELD_TYPE` extend GAS per-segment/per-symbol storage.
- Risks: a large amount of behavior is hidden behind macros and conditional compilation, so object-format differences matter a lot; relocation forcing is intentionally conservative for ELF shared-library support; PIC mode, compact EH, and IRIX-specific branches can easily diverge from non-ELF paths.
- Study notes: treat this file as the contract surface for the MIPS port. To understand actual behavior, follow the declared functions in `tc-mips.c`, especially fixup forcing, file-finalization hooks, delay-slot flushing, and DWARF/CFI relocation rules.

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

## `sources/binutils-gdb/gas/config/tc-mmix.h`
- Purpose: MMIX target hook header that binds GAS generic hooks to the MMIX backend and enables MMIX/mmixal-specific parsing behavior.
- Important configuration: target is fixed to `elf64-mmix`, `bfd_arch_mmix`, big-endian; registers `:` and `@` as symbol syntax features; enables labels without colons, working `.word`, generic relax-table use, custom frag type storage, global register symbols, and one-byte DWARF line minimum instruction length.
- Important hook mappings: `md_start_line_hook -> mmix_handle_mmixal`, `md_begin`, `md_finish`, `md_relax_frag`, `tc_adjust_symtab`, `tc_frob_file_before_fix`, `md_elf_section_change_hook`, `md_do_align`, `TC_FORCE_RELOCATION`, and `MD_PCREL_FROM_SECTION`. `md_parse_name` and `md_operand` are central to mmixal predefined symbols, `@` current-location syntax, hex `#` constants, and special fb-label parsing.
- Dependencies/integration: closely couples parser internals to `tc-mmix.c` helpers (`mmix_parse_predefined_name`, `mmix_prefix_name`, `mmix_fb_label`, `mmix_assemble_return_nonzero`). It also extends GAS symbol and segment storage through `TC_SYMFIELD_TYPE` and `TC_SEGMENT_INFO_TYPE`.
- Risks: this header encodes a lot of target behavior in macros rather than functions, so parser semantics depend on compile-time expansion order; the `tc_frob_symbol` globalization logic and symbol canonicalization rules are easy to misread because register-section symbols are treated specially.
- Study notes: read this header alongside `tc-mmix.c`; most “why does GAS do that?” questions come from these macro overrides rather than the C bodies alone.

## `sources/binutils-gdb/gas/config/tc-mn10200.c`
- Purpose: assembler backend for Matsushita MN10200, implementing register parsing, opcode matching against `opcode/mn10200.h`, operand encoding, assembler-side branch/jump relaxation, and relocation generation.
- Important symbols/configuration: sorted register tables for data/address/other registers; `md_relax_table` defines size/range ladders for `bCC`, `bCCx`, `jsr`, and `jmp`; `fixups[]` accumulates deferred operand expressions; `linkrelax` is forced on in `md_begin`, making linker/assembler relaxation central to the design.
- Core implementation:
  - Register recognition via `reg_name_search` and `*_register_name`.
  - Opcode selection/encoding in `md_assemble`, including fallback among same-name opcodes until operands match.
  - Relax conversion in `md_convert_frag`, which rewrites short branches into longer sequences by inverting conditions, synthesizing fake labels, and emitting PC-relative fixups.
  - Relocation output in `tc_gen_reloc`; direct fixup application is intentionally unsupported (`md_apply_fix` aborts).
- Dependencies/integration: depends on operand/opcode metadata from `opcode/mn10200.h`, GAS expression/fixup/frag machinery, and BFD relocation lookup. Instruction emission uses mixed byte ordering: opcode portions big-endian, some immediates little-endian.
- Risks:
  - Relaxation code is highly hand-coded by subtype and duplicates branch-condition inversion tables; maintenance errors here can silently produce wrong control flow.
  - Because `linkrelax` is always enabled and `md_apply_fix` aborts, the backend assumes the relax/reloc pipeline is used correctly everywhere.
  - Encoding rules are format-sensitive and endian-mixed, which is easy to break when adding opcodes.
- Study notes: the opcode matcher in `md_assemble` and subtype actions in `md_convert_frag` are the two highest-value areas. Keep the relax subtype numbers aligned with `md_relax_table`; that mapping is implicit.

## `sources/binutils-gdb/gas/config/tc-mn10200.h`
- Purpose: minimal hook header for the MN10200 GAS backend.
- Important configuration: target is little-endian `elf32-mn10200` on `bfd_arch_mn10200`; enables numeric local labels and working `.word`; uses little-endian number emission via `md_number_to_chars`.
- Integration hooks: exports `md_relax_table` as the generic relax table and disables relocation adjustment with `tc_fix_adjustable(FIX) 0`; `md_operand` is empty, so operand specialization stays in the C backend.
- Dependencies/integration role: this header is intentionally thin because most behavior lives in `tc-mn10200.c`; its main job is to select architecture/format and declare relaxation policy to GAS.
- Risks/study notes: the small surface is deceptive because it hard-codes “always little-endian” and “don’t adjust relocs,” both of which strongly constrain backend expectations. Read it as the policy summary for the larger C file.

## `sources/binutils-gdb/gas/config/tc-mn10300.c`
- Purpose: richer assembler backend for MN10300/AM30/AM33/AM33_2, handling multi-architecture opcode selection, register parsing across integer/extended/FP spaces, PIC/TLS relocation syntax, instruction encoding, assembler/linker relaxation, and debug/align interaction.
- Important symbols/configuration:
  - `current_machine` plus `HAVE_AM30/HAVE_AM33/HAVE_AM33_2` gate opcode/register availability.
  - `md_relax_table` covers `bCC`, uncommon 3-byte branches, `call`, `calls`, `jmp`, and `fbCC`.
  - `fixups[]`, `mn10300_reg_operands[]`, and `GOT_symbol` support deferred operands, register no-match validation, and PIC-related relocation tracking.
  - `.am30`, `.am33`, `.am33_2`, `.mn10300` pseudo-ops switch architectures at assembly time.
- Core implementation:
  - Register parsing helpers for multiple register classes and architecture-gated “other” registers.
  - `mn10300_parse_name` parses suffix reloc syntax like `@GOT`, `@GOTOFF`, `@PLT`, and TLS forms into `O_PIC_reloc`.
  - `mn10300_check_fixup` normalizes PIC/TLS expressions and rejects unsupported placements.
  - `md_assemble` performs opcode trial matching, architecture checks, special operand syntax handling, no-match register validation, and size-sensitive mixed-endian emission.
  - `md_convert_frag`, `md_estimate_size_before_relax`, `md_pcrel_from`, and `tc_gen_reloc` implement complex relaxation and symbol-difference relocation behavior.
- Dependencies/integration: depends on `opcode/mn10300.h`, DWARF hooks, BFD relocation types including MN10300-specific GOT/TLS/ALIGN/SYM_DIFF relocs, and GAS frag/fixup logic. It explicitly cooperates with linker relaxation by preserving relocations and by marking instruction-containing frags.
- Risks:
  - Extremely format-sensitive emission path with many special cases for endian layout and operand packing.
  - PIC/TLS parsing mutates expression forms and relies on specific placement rules; unsupported combinations are easy to mishandle.
  - Relaxation correctness depends on not prematurely simplifying code-section symbol differences; multiple helper paths exist solely to avoid that.
  - Architecture gating is spread across register parsing, opcode eligibility, and pseudo-ops, so feature support bugs can be subtle.
- Study notes: first map the three layers: operand parsing, instruction encoding, then relaxation/relocations. The most backend-specific logic lives in `mn10300_parse_name`, `mn10300_check_fixup`, `md_assemble`, and `tc_gen_reloc`.

## `sources/binutils-gdb/gas/config/tc-mn10300.h`
- Purpose: hook header for the MN10300 backend, especially around relaxation-aware relocation policy and PIC/TLS expression support.
- Important configuration: little-endian target, `DIFF_EXPR_OK`, `_GLOBAL_OFFSET_TABLE_` name, `DWARF2_LINE_MIN_INSN_LENGTH 1`, relocation expansion enabled up to 2 records, and `TC_FRAG_TYPE bool` so frags can be marked as containing instructions.
- Important hook mappings: `TC_FORCE_RELOCATION`, `TC_FORCE_RELOCATION_LOCAL`, `TC_FORCE_RELOCATION_SUB_SAME`, `TC_VALIDATE_FIX_SUB`, `TC_LINKRELAX_FIXUP`, `tc_fix_adjustable`, `md_allow_local_subtract`, `HANDLE_ALIGN`, and `TC_CONS_FIX_NEW`. `md_parse_name` is redirected to the backend PIC/TLS parser.
- Dependencies/integration: codifies the backend’s key policy that linker relaxation must be preserved, especially for PC-relative fixups, same-section subtraction, `.align`, and code-section references. It also introduces `O_PIC_reloc` as a target-specific expression opcode carrier.
- Risks: this header deliberately duplicates internal `write.c` logic (`GENERIC_FORCE_RELOCATION_LOCAL`) to catch upstream drift at compile time; that is useful but brittle. The macros also make debug-section and SEC_CODE behavior integral to correctness, not just optimization.
- Study notes: this file is the best summary of the backend’s relaxation philosophy. Read it before the C file if the goal is to understand why seemingly-resolvable fixups are intentionally left for the linker.
