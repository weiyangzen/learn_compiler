# Research: sources/binutils-gdb/bfd/elf32-dlx.c

Source group: `group-000104-f9d1a99803eb`
Grouped report: `Docs/researches/groups/group-000104-f9d1a99803eb_research.md`

## `sources/binutils-gdb/bfd/elf32-dlx.c`

- Purpose: 32-bit DLX ELF backend using REL relocations, with custom handling for `%hi/%lo`, PC-relative branches/jumps, and GC-related vtable relocations.
- Important symbols/config:
  - `skip_dlx_elf_hi16_reloc` is a global behavior switch exposed by `set_dlx_skip_hi16_flag()`.
  - `_bfd_dlx_elf_hi16_reloc()` compensates for GAS behavior around `%hi` relocations.
  - `elf32_dlx_relocate16()` and `elf32_dlx_relocate26()` implement DLX-specific PC-relative branch/jump relocation and require source/target to remain in the same output section.
  - Main howto table `dlx_elf_howto_table[]` is supplemented by standalone special howtos for rel16/rel26/hi16/lo16.
- Dependencies: core BFD ELF headers, `elf/dlx.h`, and local declaration header `elf32-dlx.h`.
- Integration role:
  - Supplies reloc lookup by code/name, `info_to_howto_rel`, a small `check_relocs` GC hook, and target registration macros.
  - Uses `#define` aliases near the top so local function names become the backend hooks consumed by `elf32-target.h`.
- Risks:
  - The file calls out multiple “hack” paths and comments about assembler/linker mismatch; behavior is intentionally workaround-heavy.
  - `skip_dlx_elf_hi16_reloc` is global state affecting relocation semantics process-wide.
  - `ELF_MAXPAGESIZE` is marked `FIXME` and explicitly described as wrong.
  - Branch/jump relocators reject cross-section control flow, which is a strong backend constraint.
- Study notes:
  - The most instructive parts are the `%hi/%lo` workaround and the split between table-driven relocations versus bespoke branch/jump handlers.
