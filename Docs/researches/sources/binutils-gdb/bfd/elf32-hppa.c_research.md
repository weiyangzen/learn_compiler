# Research: sources/binutils-gdb/bfd/elf32-hppa.c

Source group: `group-000106-b38f3d432ddc`
Grouped report: `Docs/researches/groups/group-000106-b38f3d432ddc_research.md`

## `sources/binutils-gdb/bfd/elf32-hppa.c`
- Purpose: full PA-RISC 32-bit ELF backend handling relocations, GOT/PLT/TLS, dynamic linking, linker-generated stubs, symbol visibility rules, copy-reloc policy, core-note parsing, and final-link instruction patching.
- Important symbols/configuration: `elf32_hppa_link_hash_table` extends the ELF link hash with stub tables, segment bases, TLS bookkeeping, and stub grouping state; `elf32_hppa_stub_hash_entry` records per-stub placement and target data; constants like `PLT_ENTRY_SIZE`, `GOT_ENTRY_SIZE`, and stub sizes define ABI-visible layout. Three target variants are produced at the bottom: HP-UX, GNU/Linux, and NetBSD.
- Stub/linker integration: `elf32_hppa_setup_section_lists`, `elf32_hppa_next_input_section`, `group_sections`, `get_local_syms`, `elf32_hppa_size_stubs`, and `elf32_hppa_build_stubs` implement long-branch/import/export stub discovery, grouping, sizing, and emission. `hppa_type_of_stub` decides whether a call needs a stub based on PLT state and branch reach.
- Dynamic linking/TLS: `elf32_hppa_check_relocs`, `allocate_plt_static`, `allocate_dynrelocs`, `elf32_hppa_late_size_sections`, `elf32_hppa_finish_dynamic_symbol`, and `elf32_hppa_finish_dynamic_sections` collectively size and fill `.plt`, `.got`, `.rela.*`, copy relocs, and TLS GOT entries. TLS support distinguishes `GOT_NORMAL`, `GOT_TLS_GD`, `GOT_TLS_LDM`, and `GOT_TLS_IE`.
- Final relocation path: `final_link_relocate` performs the PA-RISC instruction-field math using `libhppa` helpers, including branch range checks, GP-relative conversions, stub redirection, and segment-relative/TLS transforms; `elf32_hppa_relocate_section` wraps that with symbol resolution plus GOT/PLT/TLS relocation emission.
- Dependencies: tightly coupled to `elf/hppa.h`, `libhppa.h`, local declarations in `elf32-hppa.h`, and shared HPPA helpers in `elf-hppa.h`. It also relies heavily on generic ELF callback hooks and linker hash-table traversal.
- Risks: this is state-heavy and ABI-sensitive code with many implicit invariants, low-bit tagging of GOT/PLT offsets as initialization flags, and multiple `abort()` sites on unexpected encodings/state; stub grouping heuristics directly affect reachability; `RELATIVE_DYNRELOCS` is disabled here, so all supported copied dynamic relocs are treated as absolute.
- Study notes: read in lifecycle order: `check_relocs` -> size/allocate dynamic sections -> size/build stubs -> `relocate_section`/`final_link_relocate` -> finish dynamic sections. The file’s opening commentary about stub types is essential context for the middle third of the implementation.
