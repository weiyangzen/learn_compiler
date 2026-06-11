## `sources/binutils-gdb/bfd/elf32-xtensa.c`

This chunk is the linker relaxation core for Xtensa ELF, covering literal coalescing/movement, relocation retargeting, property-table compaction, symbol/value fixups, and final backend registration. It reads like the second and third relaxation passes plus backend glue, not the full file.

- Purpose:
  - `relocations_reach`, `coalesce_shared_literal`, and `move_shared_literal` decide whether duplicate literals can be merged or physically moved without breaking PC-relative reachability or section alignment rules.
  - `relax_section` applies queued `text_action`s to section contents and relocations: retargets relocs, removes dead literals/instructions, rewrites diff reloc addends, materializes moved literals, and resizes section contents.
  - `relax_property_section` performs analogous relocation/size updates for Xtensa property sections and also compacts adjacent/empty property entries.
  - `relax_section_symbols` adjusts local/global symbol values and function sizes after bytes are removed.
  - `do_fix_for_relocatable_link` and `do_fix_for_final_link` consume deferred `reloc_bfd_fix` records during relocation.
  - The tail of the chunk defines section classification/name helpers and registers the Xtensa ELF backend via `elf32-target.h`.

- Important symbols and configuration:
  - `xtensa_relax_info` is the central per-section state: `action_list`, `removed_list`, relocation storage, and booleans like `is_relaxable_literal_section` / `is_relaxable_asm_section`.
  - `text_action` kinds drive rewrite behavior: `ta_remove_literal`, `ta_remove_insn`, `ta_fill`, `ta_narrow_insn`, `ta_widen_insn`, `ta_add_literal`, `ta_convert_longcall`, `ta_remove_longcall`, `ta_none`.
  - `removed_literal` mappings let operand relocations follow coalesced/moved literals across sections.
  - Property flags such as `XTENSA_PROP_NO_TRANSFORM`, `XTENSA_PROP_UNREACHABLE`, `XTENSA_PROP_ALIGN`, `XTENSA_PROP_INSN_BRANCH_TARGET`, `XTENSA_PROP_INSN_LOOP_TARGET` gate what may be merged or resized.
  - `elf32xtensa_no_literal_movement` is a hard stop for cross-location literal movement.
  - Backend config macros at the end set Xtensa ELF identity and behavior, e.g. `ELF_MACHINE_CODE`, `elf_backend_can_gc_sections`, `elf_backend_special_sections`, and hook bindings like `bfd_elf32_bfd_relax_section` / `elf_backend_relocate_section`.

- Key dependencies visible here:
  - BFD/ELF internals: `asection`, `bfd`, `Elf_Internal_Rela`, `Elf_Internal_Sym`, section/group APIs, linker hash tables, dynamic section sizing, and callback error reporting.
  - Xtensa ISA helpers: `xtensa_operand_do_reloc`, `xtensa_operand_encode`, `xtensa_isa_init`; `pcrel_reloc_fits` depends on real operand encoding constraints rather than a simple numeric range check.
  - Local support routines/types from the same file or nearby code: `r_reloc_*`, `retrieve_*` / `release_*`, `pin_*`, `find_removed_literal`, `offset_with_removed_text_map`, `removed_by_actions_map`, `check_section_ebb_pcrels_fit`, `compute_removed_action_diff`, `move_literal`, `contract_asm_expansion`.
  - Data-structure support: `splay_tree_foreach`, sorted relocation arrays, and `qsort` with `internal_reloc_compare`.

- Integration role:
  - This code is the mutation stage after relaxation decisions have been recorded: it converts abstract “remove/move/fill” plans into actual section bytes, relocation tables, symbol values, and dynamic relocation section sizes.
  - `xtensa_callback_required_dependence` exposes literal dependencies to other linker scheduling/layout logic, including synthetic `.plt*` to `.got.plt*` dependencies.
  - `elf_xtensa_special_sections` forces default literal sections to carry `SHF_EXECINSTR`, which matters for final placement (notably noted for Linux kernel modules).
  - The final macro block is the handoff from implementation to the generic ELF backend framework.

- Risks and sharp edges:
  - The rewrite path is highly stateful and mutates contents, reloc arrays, sizes, and symbol tables in place; correctness depends on `pin_*` / `release_*` discipline and sorted relocations.
  - `move_shared_literal` rejects moves if any affected PC-relative relocation no longer fits, but the logic spans multiple sections and alignment-fill side effects, making it fragile.
  - `relax_section` has `BFD_ASSERT`-guarded “not implemented/TBD” comments around some virtual/add-literal paths; those paths are expected to be safe in current use, but they are visibly delicate.
  - `translate_reloc_bfd_fix` assigns `new_fix.target_offset = new_offset;` twice; harmless, but a sign this path is easy to get wrong.
  - Dynamic relocation shrinking (`shrink_dynamic_reloc_sections`) manually updates `.rela.*`, `.plt*`, and `.got.plt*` sizes/counts; off-by-one mistakes here would corrupt loader metadata.
  - Property-table compaction assumes relocations are sortable and that entries are not referenced in the middle; the file comments explicitly say the algorithm does not support relocations into the middle of property sections.

- Study notes:
  - Read this chunk as a pipeline: decide whether literals can move, record actions/fixes, then apply actions in `relax_section` / `relax_property_section`, then repair symbol values in `relax_section_symbols`.
  - The most important mental model is the distinction between:
    - moving/removing bytes within a section via `action_list`
    - retargeting references via `removed_list`
    - deferring cross-BFD relocation corrections via `reloc_bfd_fix`
  - For ABI/binary-tooling relevance, focus on relocation kinds handled specially here: `R_XTENSA_NONE`, `R_XTENSA_ASM_SIMPLIFY`, `R_XTENSA_DIFF*`, `R_XTENSA_PDIFF*`, `R_XTENSA_NDIFF*`, `R_XTENSA_32`, and `R_XTENSA_PLT`.
  - No tests are visible in this chunk; validation appears to rely on assertions, relocation overflow checks, and linker callback diagnostics.
