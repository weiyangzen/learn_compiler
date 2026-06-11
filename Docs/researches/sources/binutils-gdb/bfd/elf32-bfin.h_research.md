# Research: sources/binutils-gdb/bfd/elf32-bfin.h

Source group: `group-000102-7173ba152801`
Grouped report: `Docs/researches/groups/group-000102-7173ba152801_research.md`

## `sources/binutils-gdb/bfd/elf32-bfin.h`
Purpose: tiny public header exposing Blackfin embedded-relocation generation to other BFD/ld code.

Important symbols/configuration:
- Declares `bfd_bfin_elf32_create_embedded_relocs(...)`.

Dependencies/integration:
- Depends on BFD types (`bfd`, `bfd_link_info`, `bfd_section`).
- Matches the implementation in `elf32-bfin.c`, where it emits runtime relocation records for `--embedded-relocs`.

Risks:
- Header contains only the prototype, so correctness depends entirely on call-site/implementation agreement; no extra type wrappers or comments document the record format here.

Study notes:
- Use this as the entry point marker for the embedded-relocs feature; the actual format is defined only in the `.c` implementation.
