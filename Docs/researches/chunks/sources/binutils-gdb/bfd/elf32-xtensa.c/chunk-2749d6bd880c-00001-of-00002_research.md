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
