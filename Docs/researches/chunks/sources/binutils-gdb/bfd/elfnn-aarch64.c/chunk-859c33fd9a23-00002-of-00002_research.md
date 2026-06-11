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
