# Research: sources/binutils-gdb/gas/config/tc-xtensa.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/config/tc-xtensa.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-xtensa.c/chunk-b465f834097d-00001-of-00002_research.md` |
| 2 | 262144-357037 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-xtensa.c/chunk-b465f834097d-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b465f834097d-00001-of-00002`

## `sources/binutils-gdb/gas/config/tc-xtensa.c`

Partial view of the Xtensa GAS machine-dependent backend. This chunk covers most of the frontend-to-midend pipeline: target option parsing, assembler directives, instruction parsing, idiom/macro rewriting, operand/relocation handling, FLIX/VLIW bundle assembly, literal pool and trampoline bookkeeping, erratum workarounds, alignment policy, relaxation preparation, and many GAS hook implementations.

Important symbols and configuration:
- Global target/config flags drive most behavior: `density_supported`, `absolute_literals_supported`, `microarch_earliest`, `xtensa_fetch_width`, `use_literal_section`, `produce_flix`, `align_targets`, `opt_linkrelax`, `use_trampolines`, `auto_litpools`, `prefer_const16`, `prefer_l32r`, and multiple `workaround_*` booleans.
- Directive state is tracked by `directive_state[]` plus `directive_state_stack`; supported `.begin/.end` modes include `literal`, `transform`, `longcalls`, `schedule`, `literal_prefix`, and `absolute-literals`.
- Literal handling uses `lit_state`, `seg_list`, `sym_list`, `litpool_frag`, `litpool_seg`, `xtensa_mark_literal_pool_location`, `xg_assemble_literal`, and `xtensa_maybe_create_literal_pool_frag`.
- Instruction placement/relaxation relies on `TInsn`, `IStack`, `vliw_insn`, `op_placement_info`, `TransitionRule`, and helpers such as `xg_translate_idioms`, `xg_expand_assembly_insn`, `xg_assembly_relax`, `finish_vinsn`, and `xg_assemble_vliw_tokens`.
- Relocation suffix parsing is centralized in `suffix_relocs`, `xtensa_elf_suffix`, `map_suffix_reloc_to_operator`, and `map_operator_to_reloc`; supported suffixes include `@l`, `@h`, `@plt`, `@pcrel`, and TLS-related forms.
- Backend/fragments integration is visible in `frag_flags`, per-frag `tc_frag_data` updates, `xtensa_set_frag_assembly_state`, `md_apply_fix`, `md_pcrel_from`, `tc_gen_reloc`, and `xtensa_relax_frag`.
- Resource/scheduling logic for FLIX bundles uses `resource_table`, `resources_conflict`, `find_vinsn_conflicts`, and `check_t1_t2_reads_and_writes`.
- ABI/tooling metadata is emitted by `xtensa_add_config_info` into `.xtensa.info`.

Dependencies visible here:
- GAS core headers and APIs: `as.h`, `subsegs.h`, fragment/fixup functions, pseudo-op table, symbol helpers, debug emission.
- Xtensa-specific libraries/tables: `tc-xtensa.h`, `xtensa-relax.h`, `xtensa-istack.h`, `xtensa-dynconfig.h`, `elf/xtensa.h`, plus the imported `xtensa_default_isa`.
- BFD relocation and section APIs are used throughout for relocation lookup, object emission, section flags, and ABI/private flag setup.
- DWARF/STABS integration appears in `dwarf2dbg.h`, `dwarf2_emit_label`, `dwarf2_gen_line_info`, and the temporary STABS suppression inside bundles.

Integration role:
- This file is the Xtensa target’s main GAS hook implementation: `xtensa_init`, `md_begin`, `md_parse_option`, `md_show_usage`, `md_assemble`, `xtensa_flush_pending_output`, `xtensa_frob_label`, `xtensa_handle_align`, `xtensa_elf_section_change_hook`, `md_apply_fix`, `md_estimate_size_before_relax`, `tc_gen_reloc`, and `xtensa_md_finish`.
- The instruction flow is: parse line -> rewrite idioms/pseudo-ops -> parse operands/registers/reloc suffixes -> optionally simplify or pre-expand -> assemble single op or FLIX bundle -> emit frags/fixups/literals -> post-pass cleanup/workaround marking -> later relaxation/linker cooperation.
- The code also bridges assembler-time and linker-time relaxation by tagging frags, forcing relocations in relaxable sections, and emitting Xtensa property/alignment metadata.

Risks and sharp edges:
- Very stateful design: many globals (`directive_state`, `cur_vinsn`, literal pool state, workaround flags, `past_xtensa_md_finish`) make ordering bugs plausible.
- Several behaviors are phase-sensitive and guarded only by conventions/asserts, especially around `md_finish`, frag finalization, and bundle parsing.
- Erratum handling is partly hard-coded (`get_expanded_loop_offset`, literal pool/trampoline thresholds, branch range constants, short-loop rules); these must stay aligned with external ISA/relaxation tables.
- Literal pools and trampolines are heuristic and interdependent with relaxation; subtle off-by-range issues are possible.
- Some parsing paths are intentionally permissive or compatibility-driven (`generics`/`relax` aliases, old user-register spellings), which increases surface area.
- This chunk ends mid-`xtensa_relax_frag`, so final relaxation cases and some helper implementations are not visible here.

Study notes:
- Start with `md_assemble`, `emit_single_op`, `finish_vinsn`, and `xtensa_md_finish` to understand the full lifecycle.
- Keep the front-end vs backend distinction in mind: early idiom replacement/simplification is separate from frag relaxation and linker relaxation.
- Track how one symbolic immediate becomes either a direct fixup, a literal, a widened instruction, or a trampoline-assisted jump.
- For ABI/binary output questions, focus on `md_apply_fix`, `md_pcrel_from`, `xtensa_force_relocation`, `tc_gen_reloc`, property flags, and `.xtensa.info`.

### Chunk 2: `chunk-b465f834097d-00002-of-00002`

## `sources/binutils-gdb/gas/config/tc-xtensa.c`
This chunk is the Xtensa GAS backend’s mid/late assembly pipeline: it decides how machine-dependent `fragS` nodes expand during relaxation, converts them into final bytes, manages trampolines and literal pools, and emits Xtensa property metadata sections. It is also where low-level Xtensa instruction encode/decode helpers and section-renaming support live.

- Purpose:
  - Alignment relaxation uses `relax_frag_for_align`, `future_alignment_required`, `find_address_of_next_align_frag`, and `bytes_to_stretch` to decide whether to widen narrow instructions or inject 2/3-byte NOPs.
  - Immediate relaxation uses `relax_frag_immed` plus `convert_frag_immed` to replace out-of-range instructions with expanded sequences, add literal usage, and optionally route jumps through trampolines.
  - Final frag materialization happens in `md_convert_frag` via `convert_frag_align_next_opcode`, `convert_frag_narrow`, `convert_frag_fill_nop`, and `convert_frag_immed`.
  - Literal placement and movement are handled by `xtensa_assign_litpool_addresses`, `xg_find_litpool`, `xtensa_move_literals`, and section-switch helpers.
  - Property-table generation for `.xt.lit` and `.xt.prop` happens in `xtensa_post_relax_hook`, `xtensa_create_property_segments`, and `xtensa_create_xproperty_segments`.

- Important symbols/configuration:
  - Frag subtypes drive nearly everything: `RELAX_SLOTS`, `RELAX_IMMED*`, `RELAX_FILL_NOP`, `RELAX_UNREACHABLE`, `RELAX_TRAMPOLINE`, `RELAX_LITERAL*`, `RELAX_LITERAL_POOL_*`.
  - `tc_frag_data` is the central per-frag state store: `text_expansion[]`, `literal_expansion[]`, `slot_subtypes[]`, `slot_symbols[]`, `slot_offsets[]`, `literal_frags[]`, `is_no_density`, `is_aligning_branch`, `is_literal`, `is_insn`, `is_unreachable`, `alignment`, etc.
  - Global/target knobs visible here include `xtensa_fetch_width`, `align_targets`, `use_literal_section`, `auto_litpools`, `workaround_b_j_loop_end`, `warn_unaligned_branch_targets`, and `directive_state[directive_absolute_literals]`.
  - Opcode/format placement is precomputed in `init_op_placement_info_table` and queried with `opcode_fits_format_slot`, `xg_get_single_size`, `xg_get_single_format`, `xg_get_single_slot`.

- Dependencies and external contracts:
  - Heavy dependence on GAS/BFD internals: `fragS`, `fixS`, `segT`, `subseg_set`, `frag_variant`, `frag_wane`, `frag_align`, `fix_new`, `fix_new_exp`, `bfd_section_*`, `elf_group_name`, `elf_set_group_name`.
  - Heavy dependence on Xtensa ISA helpers: `xtensa_opcode_*`, `xtensa_format_*`, `xtensa_insnbuf_*`, `xtensa_operand_*`, `xtensa_opcode_encode/decode`.
  - Relaxation assumes upstream helpers not shown here behave consistently: `xg_assembly_relax`, `xg_is_relaxable_insn`, `xg_emit_insn_to_buf`, `xg_symbolic_immeds_fit`, trampoline index helpers, alignment helpers, and literal-pool creation helpers.

- Integration role:
  - This code sits between parsed Xtensa instructions and final object-file layout.
  - It bridges frontend instruction modeling (`TInsn`, `vliw_insn`, `IStack`) with backend fragment/fixup machinery.
  - It also annotates the final binary with Xtensa-specific property sections, which downstream tools/linkers may consume.

- Risks and tricky behavior:
  - Relaxation is stateful across passes; fields like `relax_seen`, `text_expansion`, and `literal_expansion` must stay monotonic enough to avoid infinite or inconsistent passes.
  - `RELAX_LITERAL_NR` is explicitly a workaround path that mutates later `fr_address` values after literal-section relaxation; comments admit this can break later alignments.
  - Trampoline handling mutates original branch targets in-place and updates chain metadata; wrong indexing or missing `relax_seen = false` would leave stale reachability decisions.
  - `xtensa_move_literals` physically splices frags and fixups across `frchain`s; this is structurally delicate and easy to break if invariants about empty fill/alignment frags change.
  - Property-table coalescing (`xtensa_xt_block_combine`) depends on exact flag compatibility and alignment semantics; bad flag synthesis would corrupt metadata ranges.
  - Some code uses static cached buffers (`vbuf`, `slotbuf`, `insnbuf`), which is fine in GAS’s model but makes reentrancy/thread-safety impossible.

- Study notes:
  - Read this chunk in four passes: `relax_frag_*` decision logic, `md_convert_frag` materialization logic, literal/trampoline section movement, then property-table emission.
  - Track `fragP->fr_fix`, `fr_var`, `fr_address`, and `tc_frag_data.*expansion` together; most correctness issues reduce to those offsets.
  - `TInsn`/`IStack`/`vliw_insn` form a useful abstraction ladder: single logical instruction, expansion sequence, encoded bundle.
  - The rename-section support at the end (`build_section_rename`, `xtensa_section_rename`) is comparatively isolated and only remaps section names with duplicate/conflict checks.
