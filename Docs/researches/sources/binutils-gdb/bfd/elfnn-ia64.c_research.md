# Research: sources/binutils-gdb/bfd/elfnn-ia64.c

Source group: `group-000130-04661178267b`
Grouped report: `Docs/researches/groups/group-000130-04661178267b_research.md`

## `sources/binutils-gdb/bfd/elfnn-ia64.c`

Purpose: IA-64 ELF backend implementation for BFD/linker, parameterized by `ARCH_SIZE == NN` and instantiated via `elfNN-target.h`. It covers IA-64 object-file parsing, relocation decoding, linker relaxation, GOT/PLT/function-descriptor allocation, TLS handling, dynamic relocation emission, ELF flag merging, and an HP-UX-specific backend variant.

Important symbols and configuration:
- `struct elfNN_ia64_dyn_sym_info` is the core per-symbol/per-addend state machine. It tracks offsets into `.got`, `.opd`, `.IA_64.pltoff`, `.plt`, TLS GOT slots, deferred dynamic reloc counts, and `want_*` / `*_done` bitfields.
- `struct elfNN_ia64_link_hash_table` extends `elf_link_hash_table` with IA-64 sections (`fptr_sec`, `pltoff_sec`, relocation companions), GP-range bookkeeping (`min_short_sec`, `max_short_sec`), and a local-symbol hash table.
- `get_dyn_sym_info()` is a central allocator/lookup layer for addend-sensitive relocation state. It uses append-then-sort behavior plus `sort_dyn_sym_info()` deduplication to make later lookups fast.
- Hard-coded linker stubs and ABI constants drive codegen: `plt_header`, `plt_min_entry`, `plt_full_entry`, `oor_brl`, `oor_ip`, `ELF_DYNAMIC_INTERPRETER`, `PLT_*` sizes, `PLT_RESERVED_WORDS`.
- Backend registration happens almost entirely through macro hooks near the end of the file, mapping generic ELF backend callbacks to IA-64 implementations, then re-including `elfNN-target.h` for the HP-UX big-endian target.

Dependencies and visible integration:
- Depends heavily on generic BFD/ELF machinery from `bfd.h`, `elf-bfd.h`, `libbfd.h`, plus IA-64 opcode/ABI helpers from `opcode/ia64.h`, `elf/ia64.h`, and `elfxx-ia64.h`.
- Integrates with linker phases through hooks such as `elfNN_ia64_check_relocs`, `elfNN_ia64_late_size_sections`, `elfNN_ia64_relocate_section`, `elfNN_ia64_finish_dynamic_symbol`, and `elfNN_ia64_final_link`.
- Uses BFD allocation and symbol/section APIs throughout (`bfd_make_section_anyway_with_flags`, `_bfd_elf_create_got_section`, `elf_link_hash_traverse`, `bfd_elfNN_swap_reloca_out`, `_bfd_get_gp_value`, `_bfd_set_gp_value`).
- HP-UX divergence is explicit in helpers like `elfNN_ia64_hpux_vec`, `elfNN_hpux_init_file_header`, HP-UX common-section mapping, and alternate unwind-section naming semantics.

Integration role in the link:
- Object ingest: recognizes IA-64-specific section types/flags, synthesizes fake group sections for `.gnu.linkonce.t.*` plus unwind companions, and normalizes small common symbols into `.scommon`.
- Relaxation: `elfNN_ia64_relax_section()` performs two-pass branch/data relaxation, rewriting `brl` to `br` when in range, expanding out-of-range branches into trampolines, relaxing `LTOFF22X`/`LDXMOV`, and recalculating GOT sizing when `want_gotx` collapses into direct GP-relative access.
- Dynamic layout: `elfNN_ia64_check_relocs()` classifies relocations into GOT/PLT/FPTR/TLS/dynrel needs; `elfNN_ia64_late_size_sections()` allocates concrete offsets and sizes `.got`, `.opd`, `.plt`, `.IA_64.pltoff`, and relocation sections.
- Final relocation/writeout: `elfNN_ia64_relocate_section()` resolves static relocations, emits dynamic relocs when needed, materializes GOT/FPTR/PLTOFF entries, handles TLS base calculations, and enforces IA-64-specific relocation rules. `elfNN_ia64_finish_dynamic_sections()` finalizes `.dynamic` tags and PLT0 contents.
- Output shaping: adds IA-64-specific program headers (`PT_IA_64_ARCHEXT`, `PT_IA_64_UNWIND`), propagates `PF_IA_64_NORECOV`, sorts final unwind tables, and merges/prints IA-64 ELF header flags.

Risks and tricky areas:
- `get_dyn_sym_info()` / `sort_dyn_sym_info()` are correctness-critical and nontrivial; bugs here would corrupt per-addend relocation state, especially for merged sections and duplicate addends.
- Relaxation and GP selection interact subtly. The file even notes a FIXME that trampolines can move segments enough to change GP coverage, but GP recomputation is deferred.
- Several behaviors are name-based hacks rather than type-safe metadata, notably unwind detection, `.reloc` special-casing for EFI, and fake section-group synthesis.
- Dynamic vs local symbol decisions are phased and sometimes provisional (`maybe_dynamic`), so late symbol-resolution changes can be hard to reason about.
- TLS and FPTR handling mix static materialization with dynamic linker expectations; wrong `dynindx`/reloc-type selection would break runtime resolution.
- The file intentionally suppresses a class of link-order warnings for malformed Intel-generated unwind sections (`ignore_errors` macro hook), which hides diagnostics by design.

Study notes:
- Read this file by lifecycle, not top-to-bottom: section parsing -> `check_relocs` classification -> late sizing/allocation helpers -> `relax_section` -> `relocate_section` -> finish/final-link hooks.
- The IA-64 ABI model here relies on function descriptors (`.opd`) and PLTOFF descriptors, not just raw code addresses; that is the key architectural difference to keep in mind.
- GP-relative optimization is central: `elfNN_ia64_choose_gp()` and `elfNN_ia64_update_short_info()` explain how short-data coverage constrains layout.
- For dynamic relocation behavior, `allocate_dynrel_entries()`, `set_got_entry()`, `set_fptr_entry()`, and `set_pltoff_entry()` are the most informative functions.
- The double inclusion of `elfNN-target.h` is deliberate: first for the generic IA-64 ELF targets, then again with HP-UX-specific macro overrides.
