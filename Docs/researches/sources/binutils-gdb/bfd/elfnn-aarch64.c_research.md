# Research: sources/binutils-gdb/bfd/elfnn-aarch64.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/bfd/elfnn-aarch64.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elfnn-aarch64.c/chunk-859c33fd9a23-00001-of-00002_research.md` |
| 2 | 262144-341155 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elfnn-aarch64.c/chunk-859c33fd9a23-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-859c33fd9a23-00001-of-00002`

## `sources/binutils-gdb/bfd/elfnn-aarch64.c` (chunk 1/2)

- **Purpose:** AArch64 ELF backend for BFD/linker paths, parameterized by `ARCH_SIZE == 64/32`. This chunk covers relocation metadata, GOT/PLT/TLS handling, linker stub creation, Cortex-A53 erratum workarounds, section grouping for stubs, and the main final-relocation loop for AArch64 ELF links.

- **Key configuration/macros:**
  - `ARCH_SIZE`, `AARCH64_R(...)`, `HOWTO64/HOWTO32` switch behavior between LP64 and ILP32 encodings.
  - `IS_AARCH64_TLS_RELOC`, `IS_AARCH64_TLS_RELAX_RELOC`, `IS_AARCH64_TLSDESC_RELOC` classify TLS/TLSDESC relocations and drive relaxation.
  - PLT/GOT sizing constants (`GOT_ENTRY_SIZE`, `PLT_*_SIZE`) and hardcoded instruction templates define emitted linker-generated code.
  - `ELIMINATE_COPY_RELOCS` enables logic to avoid copy relocs when safe.

- **Important data structures:**
  - `elfNN_aarch64_howto_table[]`: central relocation descriptor table mapping ELF relocations to BFD howto metadata, overflow behavior, masks, and names.
  - `elf_aarch64_local_symbol`: per-local-symbol GOT/TLS bookkeeping (`got_type`, refcount, offsets).
  - `elf_aarch64_link_hash_entry`: per-global-symbol linker state, including GOT/PLT/TLSDESC offsets and stub cache.
  - `elf_aarch64_link_hash_table`: backend-wide linker state: PLT templates, stub tables, erratum options, relr arrays, stub grouping, local ifunc hash table.
  - `elf_aarch64_stub_hash_entry`: describes generated veneers/stubs, their target section/value, kind, and emitted offset.

- **Dependencies visible here:**
  - Heavy dependence on generic BFD/ELF infrastructure: `elf-bfd.h`, `bfdlink.h`, `elfxx-aarch64.h`, relocation helpers like `_bfd_aarch64_elf_resolve_relocation`, `_bfd_aarch64_elf_put_addend`, `_bfd_elf_append_rela`, `_bfd_elf_link_read_relocs`.
  - Uses AArch64 ELF ABI constants from `elf/aarch64.h` and backend tdata from `elf_aarch64_tdata(...)`.
  - Integrates with linker callbacks (`add_stub_section`, `layout_sections_again`, undefined/overflow/warning callbacks).

- **Integration role in the link pipeline:**
  - `elfNN_aarch64_check_relocs()` is the early scan: classifies relocations, allocates/marks GOT needs, tracks dynamic reloc needs, creates GOT/ifunc sections, and counts PLT refs.
  - `elfNN_aarch64_size_stubs()` and `elfNN_aarch64_build_stubs()` perform multi-pass veneer planning/emission for out-of-range branches, BTI-compatible branches, and Cortex-A53 erratum fixes.
  - `elfNN_aarch64_relocate_section()` is the main final-link relocation pass; it resolves symbols, applies TLS relaxation, emits GOT/TLS dynamic relocations once per symbol, and writes final instruction/data fixups.
  - `bfd_elfNN_aarch64_set_options()` transfers linker command-line policy into backend state: BTI/PAC/GCS properties, erratum modes, memtag, PLT shape.

- **TLS handling visible in this chunk:**
  - File-level comment documents the intended flow: detect TLS/TLSDESC relocs, allocate double GOT entries, emit `TLS_DTPMOD`/`TLS_DTPREL`/`TLSDESC` relocations, and patch instruction sequences.
  - `aarch64_tls_transition*` and `elfNN_aarch64_tls_relax()` implement GD/IE/LE and TLSDESC relaxations by rewriting instructions and relocations in-place.
  - GOT offsets use LSB marking (`symbol_got_offset_mark*`, `symbol_tlsdesc_got_offset_mark*`) to track whether dynamic reloc/GOT initialization has already been emitted.

- **Stub/veneer logic:**
  - Range checks use `aarch64_valid_branch_p()` and `aarch64_valid_for_adrp_p()`.
  - Stub kinds include long branch, ADRP+ADD branch, BTI direct branch, and two Cortex-A53 erratum veneers.
  - Stub grouping (`group_sections`) tries to minimize veneer count while avoiding bad placement, especially around `.init`/`.fini`.

- **Erratum handling visible here:**
  - 835769: scans instruction streams for memory-op + multiply-accumulate hazard sequences, creates veneers, and later patches original code to branch to them.
  - 843419: scans for ADRP-based hazardous sequences near page boundaries, then either rewrites `ADRP -> ADR` or branches to a veneer depending on configured workaround mode.
  - Mapping symbols are used to distinguish code/data spans before scanning (`bfd_elfNN_aarch64_init_maps`, `elfNN_aarch64_section_map_add`).

- **Risks / tricky areas:**
  - Many code paths mutate both instructions and relocation records in place; correctness depends on exact sequence assumptions (`BFD_ASSERT` checks are common but not exhaustive in release builds).
  - GOT/TLSDESC “mark in LSB” convention is subtle; any offset consumer that forgets to mask bit 0 would misaddress GOT entries.
  - Stub sizing/layout is iterative and stateful; double-stub BTI cases explicitly require layout stability.
  - Erratum scans rely on local instruction pattern matching and mapping-symbol accuracy; malformed/missing mapping symbols could affect detection.
  - Shared-vs-static, PIC-vs-non-PIC, default/protected/undefweak, and IFUNC cases all fork relocation behavior heavily; regressions are likely in edge combinations.

- **Study notes:**
  - Read this chunk as four layers: relocation metadata table, linker state structures, stub/erratum machinery, then final relocation/TLS relaxation.
  - The most important execution paths are `elfNN_aarch64_check_relocs()`, `elfNN_aarch64_size_stubs()`, `elfNN_aarch64_tls_relax()`, `elfNN_aarch64_final_link_relocate()`, and `elfNN_aarch64_relocate_section()`.
  - Hardcoded instruction templates and opcode macros are not just data: they are part of linker code generation ABI and must match the relocation logic exactly.
  - This is only a partial file view; later functions may complete symbol sizing/special-symbol behavior and backend registration.

### Chunk 2: `chunk-859c33fd9a23-00002-of-00002`

## `sources/binutils-gdb/bfd/elfnn-aarch64.c`

This chunk is the AArch64 ELF backend’s late-link and output path. It wires BFD/ELF backend hooks for function-symbol classification, AArch64-only section/program-header handling, linker-generated mapping symbols, dynamic section sizing/finalization, PLT/GOT/TLSDESC emission, packed relative relocations (`DT_RELR`), GNU property/object-attribute interaction, and final backend registration via `elfNN-target.h`.

- Purpose:
  - Classifies candidate function symbols in disassembly/debug contexts with `elfNN_aarch64_maybe_function_sym`, filtering out section/file/object/TLS/special symbols and most non-function ELF types.
  - Recognizes AArch64-specific sections/segments such as `SHT_AARCH64_ATTRIBUTES` and `PT_AARCH64_MEMTAG_MTE`, including creating synthetic `"memtag"` sections from program headers.
  - Emits linker-generated local symbols and `$x`/`$d` mapping symbols for stubs and PLT so downstream tools can distinguish code vs data.
  - Sizes and materializes `.plt`, `.got`, `.got.plt`, `.rela.*`, `.relr.dyn`, TLS descriptor PLT/GOT entries, and copy/GLOB_DAT/JUMP_SLOT/IRELATIVE relocations.
  - Reconciles BTI/PAC/GCS/MTE-related GNU properties and object attributes with output PLT format and dynamic tags.

- Important symbols and configuration:
  - Symbol/introspection hooks:
    - `elfNN_aarch64_maybe_function_sym`
    - `elfNN_aarch64_find_inliner_info`
    - `elfNN_aarch64_backend_symbol_processing`
  - AArch64-specific input handling:
    - `elfNN_aarch64_section_from_shdr`
    - `elfNN_aarch64_section_from_phdr`
    - `elfNN_aarch64_modify_headers`
  - Linker-generated symbol emission:
    - `elfNN_aarch64_output_map_sym`
    - `elfNN_aarch64_output_stub_sym`
    - `aarch64_map_one_stub`
    - `elfNN_aarch64_output_arch_local_syms`
  - Dynamic relocation sizing/finalization:
    - `elfNN_aarch64_allocate_dynrelocs`
    - `elfNN_aarch64_allocate_ifunc_dynrelocs`
    - `elfNN_aarch64_allocate_local_ifunc_dynrelocs`
    - `elfNN_aarch64_late_size_sections`
    - `elfNN_aarch64_finish_dynamic_symbol`
    - `elfNN_aarch64_finish_dynamic_sections`
  - `DT_RELR` packing path:
    - `record_relr`, `record_relr_dyn_got_relocs`, `record_relr_local_got_relocs`, `record_relr_non_got_relocs`
    - `sort_relr`
    - `elfNN_aarch64_size_relative_relocs`
    - `elfNN_aarch64_finish_relative_relocs`
  - PLT/GOT helpers:
    - `elf_aarch64_update_plt_entry`
    - `elfNN_aarch64_create_small_pltn_entry`
    - `elfNN_aarch64_init_small_plt0_entry`
    - `elfNN_aarch64_plt_sym_val`
  - Property/attribute integration:
    - `get_plt_type`
    - `elfNN_aarch64_link_setup_object_attributes`
    - `elfNN_aarch64_link_setup_gnu_properties`
    - `elfNN_aarch64_merge_gnu_properties`
  - Key config/macros visible here:
    - `GOT_ENTRY_SIZE`, `RELOC_SIZE(htab)`, `PLT_*` size/type constants
    - `DT_AARCH64_*`, `GNU_PROPERTY_AARCH64_FEATURE_1_*`
    - backend capability macros near the end (`elf_backend_want_got_plt`, `elf_backend_can_gc_sections`, `elf_backend_default_use_rela_p`, etc.)

- Dependencies:
  - Heavy reliance on generic BFD ELF infrastructure: `_bfd_elf_*`, `bfd_elfNN_swap_*`, `elf_link_hash_traverse`, section/header accessors, dynamic tag helpers.
  - AArch64-specific helpers and state: `elf_aarch64_hash_table`, `elf_aarch64_tdata`, `_bfd_aarch64_elf_*`, `setup_plt_values`, `aarch64_compute_jump_table_size`.
  - DWARF line/inliner support through `_bfd_dwarf2_find_inliner_info`.
  - Output behavior depends on link mode flags such as PIC/PIE/static executable, `DF_BIND_NOW`, `enable_dt_relr`, `strip_all`, and visibility/ifunc state.

- Integration role:
  - This is the backend implementation layer beneath GNU ld/BFD for AArch64 ELF output decisions.
  - The large macro block at the end binds these functions into the generic `elfNN-target.h` template, making them the active backend hooks for this target.
  - The chunk is especially central to final image layout correctness: it determines relocation section sizes, PLT/GOT contents, dynamic tags, and synthetic symbols consumed by debuggers/disassemblers.

- Risks and edge cases visible in this chunk:
  - Multiple `abort()` paths indicate hard assumptions about internal linker state; malformed/inconsistent state will terminate instead of degrading gracefully.
  - `DT_RELR` packing is iterative and convergence-limited (`relr_layout_iter > 5`), so unusual layouts could fall back to a non-shrinking size.
  - Several places depend on delicate `reloc_count` accounting, especially for PLT vs TLS descriptor reservations; off-by-one mistakes here would corrupt relocation emission.
  - Packed relative relocations only apply to aligned addresses and skip some cases conservatively; comments note at least one known FIXME around `SHN_ABS` locals.
  - Mapping-symbol recognition is intentionally strict and does not support prefixed symbols, which matters for transformed objects.
  - BTI/PAC behavior is derived partly from command-line policy and partly from merged input properties; the code explicitly distinguishes those flows, so property/option interactions are subtle.

- Study notes:
  - Read this chunk as a pipeline: size local/global reloc needs -> optionally convert some to `DT_RELR` -> allocate linker-created section buffers -> emit PLT/GOT/relocs -> patch `.dynamic`.
  - Track three parallel cases carefully: normal dynamic symbols, global/local `STT_GNU_IFUNC`, and TLS descriptor paths; they share infrastructure but diverge in relocation type and section choice.
  - The comments around `sgotplt`/`srelplt->reloc_count` are important: this backend overloads that counter to preserve ordering constraints between reserved PLT GOT entries and later relocations.
  - The final macro registration block is high value for orientation: it shows exactly which generic backend extension points this file owns in the visible subset.
