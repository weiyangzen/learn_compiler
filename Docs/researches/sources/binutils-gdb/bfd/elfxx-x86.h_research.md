# Research: sources/binutils-gdb/bfd/elfxx-x86.h

Source group: `group-000138-fc4b3fd35d25`
Grouped report: `Docs/researches/groups/group-000138-fc4b3fd35d25_research.md`

## `sources/binutils-gdb/bfd/elfxx-x86.h`
- Purpose: shared x86 ELF backend definitions. It centralizes relocation-classification macros, decision-policy macros, backend-private structs, backend hook declarations, and hook alias macros.
- Important symbols/config:
  - Relocation classifiers: `X86_*_PCREL_TYPE_P`, `X86_*_SIZE_TYPE_P`, `X86_*_GOT_TYPE_P`, `X86_*_RELATIVE_RELOC_TYPE_P`, `X86_*_NEED_DYNAMIC_RELOC_TYPE_P`.
  - Policy macros: `NEED_DYNAMIC_RELOCATION_P`, `GENERATE_DYNAMIC_RELOCATION_P`, `COPY_INPUT_RELOC_P`, `GENERATE_RELATIVE_RELOC_P`, `UNDEFINED_WEAK_RESOLVED_TO_ZERO`, `SYMBOL_NO_COPYRELOC`, `RESOLVED_LOCALLY_P`.
  - Backend-private types: `elf_x86_link_hash_entry`, `elf_x86_link_hash_table`, PLT layout structs, SFrame layout structs, relative-reloc and DT_RELR structs, `elf_x86_obj_tdata`.
  - TLS/GOT enums and predicates: `GOT_TLS_GD_P`, `GOT_TLS_GDESC_P`, `GOT_TLS_GD_ANY_P`, etc.
  - Backend hook remapping: many `#define elf_backend_* ...` aliases bind generic ELF backend hooks to x86 implementations.
  - Local GOT allocation helper: `elf_x86_allocate_local_got_info`.
- Dependencies:
  - Core BFD/ELF/linker headers plus x86 relocation headers `elf/i386.h` and `elf/x86-64.h`.
  - `elf-linker-x86.h` for linker options.
  - `sframe-api.h` for SFrame types.
- Integration role:
  - Defines the ABI between generic ELF linker code and the x86 backend.
  - Encodes most “should I emit/copy/pack this relocation?” policy in macros used from `elfxx-x86.c`.
  - Maps the backend into the generic ELF backend framework via macro overrides.
- Risks:
  - Many key decisions are macro-expanded boolean formulae; debugging behavior requires careful expansion context.
  - `struct elf_x86_link_hash_entry` overlays backend-only state onto generic linker symbols; incorrect initialization or copy logic can corrupt decisions later.
  - `elf_x86_allocate_local_got_info` packs several arrays into one allocation; pointer arithmetic must stay in sync with element counts and types.
- Study notes:
  - Treat this file as the policy layer and `elfxx-x86.c` as the execution layer.
  - The relocation-decision macros are the most important part to decode first.
  - The hook alias block near the end shows which generic ELF extension points the backend implements.
