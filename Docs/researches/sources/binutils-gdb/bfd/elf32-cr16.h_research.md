# Research: sources/binutils-gdb/bfd/elf32-cr16.h

Source group: `group-000102-7173ba152801`
Grouped report: `Docs/researches/groups/group-000102-7173ba152801_research.md`

## `sources/binutils-gdb/bfd/elf32-cr16.h`
Purpose: small header exporting the CR16 embedded-relocation helper.

Important symbols/configuration:
- Declares `bfd_cr16_elf32_create_embedded_relocs(...)`.

Dependencies/integration:
- Shared with the `.c` backend implementation and likely consumed by linker-side embedded-relocs support.
- Uses core BFD section/link-info types only.

Risks:
- No format description or helper types are exposed here; callers must rely on backend behavior in `elf32-cr16.c`.

Study notes:
- This header is only an interface seam; the runtime relocation record layout is defined in the implementation, not here.
