# Research: sources/binutils-gdb/bfd/elf32-dlx.h

Source group: `group-000104-f9d1a99803eb`
Grouped report: `Docs/researches/groups/group-000104-f9d1a99803eb_research.md`

## `sources/binutils-gdb/bfd/elf32-dlx.h`

- Purpose: tiny public header exposing the DLX hi16-relocation behavior toggle.
- Important symbols:
  - `set_dlx_skip_hi16_flag(int)` returns the new flag value after updating the global backend switch.
- Dependencies: none beyond normal C/C++ linkage support.
- Integration role: provides the external control point for the `skip_dlx_elf_hi16_reloc` hack used in `elf32-dlx.c`.
- Risks:
  - This exposes mutable global backend state instead of a per-link or per-BFD setting.
- Study notes:
  - Read alongside `_bfd_dlx_elf_hi16_reloc()` to see what behavior the flag actually disables.
