# Research: sources/binutils-gdb/bfd/elfxx-x86.c

Source group: `group-000138-fc4b3fd35d25`
Grouped report: `Docs/researches/groups/group-000138-fc4b3fd35d25_research.md`

## `sources/binutils-gdb/bfd/elfxx-x86.c`
- Purpose: the main x86 ELF backend implementation for BFD/linker work. It sizes and finalizes PLT/GOT/relocation sections, handles TLS/IFUNC/copy reloc corner cases, builds DT_RELR, emits linker-created unwind/SFrame data, and manages x86 GNU properties.
- Important symbols/config:
  - Object/hash setup: `_bfd_x86_elf_mkobject`, `_bfd_x86_elf_link_hash_table_create`, `_bfd_x86_elf_link_hash_newfunc`, `elf_x86_link_hash_table_free`.
  - Dynamic relocation sizing: `elf_x86_allocate_dynrelocs`, `elf_x86_allocate_local_dynreloc`.
  - Relocation scanning/packing: `_bfd_x86_elf_check_relocs`, `_bfd_x86_elf_link_check_relocs`, `_bfd_x86_elf_link_relax_section`.
  - Relative relocation pipeline: `elf_x86_relative_reloc_record_add`, `elf_x86_size_or_finish_relative_reloc`, `elf_x86_compute_dl_relr_bitmap`, `elf_x86_write_dl_relr_bitmap`, `_bfd_elf_x86_size_relative_relocs`, `_bfd_elf_x86_finish_relative_relocs`.
  - Dynamic section lifecycle: `_bfd_x86_elf_early_size_sections`, `_bfd_x86_elf_late_size_sections`, `_bfd_x86_elf_finish_dynamic_sections`.
  - Symbol policy: `_bfd_x86_elf_adjust_dynamic_symbol`, `_bfd_x86_elf_hide_symbol`, `_bfd_x86_elf_fixup_symbol`, `_bfd_x86_elf_copy_indirect_symbol`, `_bfd_x86_elf_link_fixup_ifunc_symbol`.
  - GNU properties: `_bfd_x86_elf_parse_gnu_properties`, `_bfd_x86_elf_merge_gnu_properties`, `_bfd_x86_elf_link_setup_gnu_properties`, `_bfd_x86_elf_link_fixup_gnu_properties`.
  - PLT unwind metadata: `_bfd_x86_elf_create_sframe_plt`, `_bfd_x86_elf_write_sframe_plt`.
- Dependencies:
  - Internal policy/types from `elfxx-x86.h`.
  - Generic ELF/BFD services such as `_bfd_elf_*`, `bfd_link_*`, section/symbol hash APIs.
  - VxWorks-specific hooks from `elf-vxworks.h`.
  - Objalloc for local symbol hash storage.
  - SFrame encoder APIs for linker-created `.sframe`.
- Integration role:
  - This is the backend implementation behind many `elf_backend_*` hooks declared/mapped in `elfxx-x86.h`.
  - It bridges frontend linker options (`elf_linker_x86_params`) to concrete ELF layout decisions for i386, x86-64, and x32.
  - It also manufactures linker-defined symbols like `_TLS_MODULE_BASE_` and may add dynamic tags like `DT_X86_64_PLT*`.
- Risks:
  - Highly stateful, phase-sensitive code; many decisions depend on exact link mode (`PIC`, `PIE`, executable, shared, VxWorks, Solaris, IBT, CET, SFrame).
  - Many `abort()`/`BFD_ASSERT()` paths assume internal invariants rather than recoverable errors.
  - DT_RELR sizing is multi-pass and intentionally avoids shrinking to prevent section-layout oscillation.
  - SFrame handling contains explicit “Dirty Hack” placeholder sizing, so that path deserves extra scrutiny.
  - Weak symbol, copy reloc, IFUNC, TLSDESC, and protected symbol handling are subtle and easy to regress.
- Study notes:
  - Read in lifecycle order: early sizing -> reloc scan -> late sizing -> finish dynamic sections.
  - Track `struct elf_x86_link_hash_table` fields while reading; most functions mutate shared section sizes/offsets there.
  - The file splits policy between macros in the header and imperative code here; both are needed to understand relocation decisions.
