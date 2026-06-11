# Research: sources/binutils-gdb/bfd/elf32-csky.h

Source group: `group-000104-f9d1a99803eb`
Grouped report: `Docs/researches/groups/group-000104-f9d1a99803eb_research.md`

## `sources/binutils-gdb/bfd/elf32-csky.h`

- Purpose: small public header for the C-SKY stub/section-list API used by the linker backend.
- Important symbols:
  - `elf32_csky_build_stubs`
  - `elf32_csky_size_stubs`
  - `elf32_csky_next_input_section`
  - `elf32_csky_setup_section_lists`
- Dependencies: uses BFD types like `bfd`, `bfd_link_info`, and `bfd_section`, but provides no local data structures.
- Integration role: this is the contract between the large backend implementation in `elf32-csky.c` and external linker code that orchestrates stub sizing/building and input-section ordering.
- Risks:
  - The header exposes only function prototypes, so callers must already know the required sequencing and invariants from the implementation.
  - No include guards or local includes are shown here; it assumes inclusion in a context where BFD types are already defined.
- Study notes:
  - Read this after `elf32-csky.c` to identify the narrow externally consumed surface amid the much larger backend.
