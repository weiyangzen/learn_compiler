# Research: sources/binutils-gdb/bfd/elf32-xtensa.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/bfd/elf32-xtensa.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf32-xtensa.c/chunk-2749d6bd880c-00001-of-00002_research.md` |
| 2 | 262144-331913 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf32-xtensa.c/chunk-2749d6bd880c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2749d6bd880c-00001-of-00002`

## `sources/binutils-gdb/bfd/elf32-xtensa.c` (partial chunk 1/2)

**Purpose:** Xtensa-specific 32-bit ELF backend for BFD. This chunk covers relocation metadata and application, dynamic linking support (`.plt`, `.got`, TLS), Xtensa property/literal table handling, ELF private flag merging, core-note parsing, and most of the linker relaxation framework for literal coalescing and longcall simplification.

**Important symbols/configuration:**
- `elf_howto_table[]`: central relocation definition table for Xtensa ELF, including classic relocations, slot/alt operand relocations, TLS relocations, PLT/GOT relocs, GNU vtable relocs, and assembler-expansion relocs.
- Global knobs:
  - `elf32xtensa_size_opt`: prefer size-first NOP removal/narrowing.
  - `elf32xtensa_no_literal_movement`: disables literal movement in final links.
  - `elf32xtensa_separate_props`: emits per-section property sections.
  - `elf32xtensa_abi`: ABI override affecting PLT entry encoding.
  - `xtensa_default_isa`: process-global ISA handle used across decode/encode helpers.
- ELF backend state:
  - `struct elf_xtensa_link_hash_entry`: tracks TLS/GOT/PLT use per symbol.
  - `struct elf_xtensa_link_hash_table`: caches dynamic sections and PLT relocation counts.
  - `struct elf_xtensa_obj_tdata`: per-object storage for local GOT/TLS bookkeeping.
- PLT/TLS constants and layouts:
  - `ELF_DYNAMIC_INTERPRETER`, `PLT_ENTRY_SIZE`, `PLT_ENTRIES_PER_CHUNK`, `TCB_SIZE`.
  - `elf_xtensa_{be,le}_plt_entry` templates encode ABI- and endianness-specific stubs.

**Dependencies:**
- BFD/ELF internals: `bfd.h`, `bfdlink.h`, `libbfd.h`, `elf-bfd.h`.
- Xtensa architecture support: `elf/xtensa.h`, `xtensa-isa.h`, `xtensa-dynconfig.h`.
- `splay-tree.h` is used heavily for ordered action tracking during relaxation.
- Relies on generic ELF helpers such as `_bfd_elf_*`, `bfd_elf_gc_record_*`, and linker callbacks in `bfd_link_info`.

**Integration role:**
- Registers Xtensa relocation lookup/name lookup/info-to-howto hooks.
- Implements section relocation for both relocatable and final links via `elf_xtensa_relocate_section`, including TLS model transitions and dynamic reloc emission.
- Creates/sizes/finishes Xtensa dynamic sections in `elf_xtensa_create_dynamic_sections`, `elf_xtensa_late_size_sections`, and `elf_xtensa_finish_dynamic_sections`.
- Owns Xtensa ELF metadata handling:
  - `elf_xtensa_merge_private_bfd_data`
  - `elf_xtensa_set_private_flags`
  - `elf_xtensa_object_p`
  - `elf_xtensa_final_write_processing`
- Supplies garbage-collection, discarded-section, and core-note hooks.
- Builds the relaxation pipeline:
  - discover relaxable sections
  - collect source relocations
  - analyze longcall simplification
  - compute text actions
  - compute/remove/coalesce/move literals
  - carry cross-input-file relocation fixes

**Key implementation areas visible here:**
- `elf_xtensa_do_reloc`: low-level relocation executor; decodes Xtensa instructions, resolves slot/operand relocations, handles `CONST16`, `L32R`, direct/windowed call checks, and reports encoding/range/alignment failures.
- `replace_tls_insn`: rewrites TLS helper instruction sequences when optimizing from dynamic models to IE/LE models.
- Property/literal tables:
  - `xtensa_read_table_entries`
  - `elf_xtensa_find_property_entry`
  - `elf_xtensa_in_literal_pool`
  These functions validate and sort property/literal table records and use relocations to recover section-relative addresses.
- PLT chunking logic:
  - `add_extra_plt_sections`
  - `elf_xtensa_create_plt_entry`
  - `.plt.N` / `.got.plt.N` / `.xt.lit.plt` / `.got.loc`
- Relaxation data structures:
  - `r_reloc`, `source_reloc`, `literal_value`, `value_map_hash_table`
  - `text_action`, `removed_literal`, `xtensa_relax_info`
  - `ebb_t` / `ebb_constraint` for extended basic block reasoning
- Action planning includes narrowing/widening density instructions, converting `L32R/CALLX` longcalls back to direct `CALL`, fill insertion/removal, and literal coalescing.

**Risks / tricky behavior:**
- Heavy use of global/static mutable state (`xtensa_default_isa`, cached opcode/format buffers, `relaxing_section`, static value-map lifecycle) implies non-reentrancy and thread-unsafety.
- Many helpers rely on exact Xtensa ISA decode/encode behavior; configuration mismatch is explicitly treated as a real failure mode.
- Relaxation is structurally complex: it mutates relocations, contents, property tables, and section sizes while preserving PC-relative fit and alignment constraints.
- TLS handling mixes link mode, symbol visibility, dynamic/static decisions, and instruction rewriting; easy place for ABI/linker regressions.
- PLT/GOT section sizing is order-sensitive and partially over-allocates before pruning with `SEC_EXCLUDE`.
- `vsprint_msg` uses a reused static buffer and `vsprintf`, so diagnostics are stateful and not robust under concurrency.
- Literal/property table correctness depends on reloc ordering, section-relative assumptions, and special-case stripping/GC behavior.

**Study notes:**
- Read this file as four subsystems layered together:
  1. relocation definitions and execution,
  2. dynamic linking/TLS/PLT management,
  3. property/literal table parsing,
  4. relaxation engine.
- The relaxation model revolves around `source_reloc` (who references a literal), `literal_value` (what the literal means), and `text_action` (how code/data shifts).
- `R_XTENSA_ASM_EXPAND` / `R_XTENSA_ASM_SIMPLIFY` are key to understanding linker-side reversal of assembler longcall expansion.
- This chunk ends mid-way through `identify_literal_placement`, so the full literal coalescing/movement outcome and later relaxation passes are only partially visible here.

### Chunk 2: `chunk-2749d6bd880c-00002-of-00002`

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
