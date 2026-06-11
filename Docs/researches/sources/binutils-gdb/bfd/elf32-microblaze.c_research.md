# Research: sources/binutils-gdb/bfd/elf32-microblaze.c

Source group: `group-000111-08466798e1a5`
Grouped report: `Docs/researches/groups/group-000111-08466798e1a5_research.md`

## `sources/binutils-gdb/bfd/elf32-microblaze.c`
Purpose: BFD ELF backend for 32-bit Xilinx MicroBlaze. It defines relocation semantics, linker hooks, relaxation, small-data handling, TLS/GOT/PLT layout, and target registration for both big- and little-endian variants.

Important symbols/configuration:
- `microblaze_elf_howto_raw` and `microblaze_elf_howto_table` define the relocation catalog, including basic absolute/PC-relative relocations, small-data relocs (`R_MICROBLAZE_SRO32`, `R_MICROBLAZE_SRW32`), dynamic/GOT/PLT forms, GNU C++ vtable markers, and TLS forms.
- `microblaze_elf_reloc_type_lookup`, `microblaze_elf_reloc_name_lookup`, `microblaze_elf_info_to_howto` are the type/name decoding layer used by BFD.
- Small-data base state is global: `ro_small_data_pointer`, `rw_small_data_pointer`, populated by `microblaze_elf_final_sdp` via `RO_SDA_ANCHOR_NAME`/`RW_SDA_ANCHOR_NAME`.
- Section-private relaxation state lives in `_microblaze_elf_section_data` with `relax_count` and `relax` table.
- Linker hash extensions:
  - `elf32_mb_link_hash_entry::tls_mask` tracks TLS usage kind per symbol.
  - `elf32_mb_link_hash_table::tlsld_got` tracks the shared TLS local-dynamic GOT slot.
- Backend config macros at the bottom wire this file into `elf32-target.h`, enabling RELA, GOT/PLT, dynrelro, section GC, relaxation, and symbol hooks.

Dependencies:
- Heavy reliance on generic ELF/BFD helpers from `elf-bfd.h` and linker macros such as `RELOC_FOR_GLOBAL_SYMBOL`, `_bfd_final_link_relocate`, `_bfd_elf_make_dynamic_reloc_section`, `_bfd_elf_create_got_section`, and ELF hash-table APIs.
- ABI constants come from `elf/microblaze.h`.
- Dynamic-link features depend on standard ELF sections like `.got`, `.got.plt`, `.plt`, `.rela.*`, `.dynbss`, `.dynrelro`.

Integration role:
- `microblaze_elf_relocate_section` is the core final-link engine. It handles:
  - relocatable vs final link paths,
  - special small-data rebasing for `.sdata/.sbss` and `.sdata2/.sbss2`,
  - GOTPC/TEXTREL/PLT immediate patching,
  - TLS GOT entry creation and dynamic relocation emission,
  - fallback dynamic relocation copying for PIC/shared linking.
- `microblaze_elf_check_relocs`, `allocate_dynrelocs`, `microblaze_elf_late_size_sections`, `microblaze_elf_finish_dynamic_symbol`, and `microblaze_elf_finish_dynamic_sections` together implement the usual ELF multi-pass dynamic-link pipeline.
- `microblaze_elf_relax_section` performs instruction-pair shortening by turning 64-bit-style split immediates into low-half-only forms when the value fits signed 16 bits, then rewrites relocations, symbols, addends, and section contents accordingly.
- `microblaze_elf_add_symbol_hook` places small common symbols into `.sbss` when `st_size <= elf_gp_size(abfd)`.

Risks:
- Much of the backend mutates section contents, reloc arrays, symbol values, and cached ELF data in place; relaxation bugs here would be subtle and link-layout dependent.
- Small-data anchors are process-global statics, not per-link objects; that is safe only if the backend is used in the expected BFD single-link flow.
- There are many `abort()`/`BFD_ASSERT()` paths in GOT/TLS handling, suggesting malformed state is treated as internal inconsistency rather than recoverable input error.
- TLS logic mixes static and dynamic cases with offset low-bit tagging (`*offp |= 1`), which is compact but fragile to misunderstand during maintenance.
- The code references `R_MICROBLAZE_TEXTREL_32_LO` in relocation handling/relaxation, but that reloc’s HOWTO entry is not visible in this subset; understanding full correctness needs the enum/header definitions.

Study notes:
- Read this file as four layers: relocation table, section/link-hash extensions, relocation application, then dynamic section sizing/finalization.
- The relaxation path is the most architecture-specific logic; trace `R_MICROBLAZE_64*` to `R_MICROBLAZE_32*_LO` rewriting plus `calc_fixup`.
- For TLS, follow `check_relocs` -> GOT refcounting -> `late_size_sections` allocation -> `relocate_section` emission -> `finish_dynamic_symbol`.
