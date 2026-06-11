# Research: sources/binutils-gdb/gold/reloc-types.h

Source group: `group-000441-913097914167`
Grouped report: `Docs/researches/groups/group-000441-913097914167_research.md`

## `sources/binutils-gdb/gold/reloc-types.h`

Purpose: small template adapter that normalizes ELF relocation access for `SHT_REL` versus `SHT_RELA`.

Important symbols/configuration:
- `template<int sh_type, int size, bool big_endian> struct Reloc_types;`
- `Reloc_types<SHT_REL,...>` exposes:
  - `Reloc = elfcpp::Rel<>`
  - `Reloc_write = elfcpp::Rel_write<>`
  - `reloc_size = Elf_sizes<size>::rel_size`
  - addend accessors that either return `0` or `gold_unreachable()`
- `Reloc_types<SHT_RELA,...>` exposes:
  - `Reloc = elfcpp::Rela<>`
  - `Reloc_write = elfcpp::Rela_write<>`
  - `reloc_size = Elf_sizes<size>::rela_size`
  - `get_r_addend`/`put_r_addend`

Dependencies:
- `elfcpp.h`
- `gold_unreachable()` from surrounding gold infrastructure.

Integration role:
- Central helper for relocation code paths that are templated over relocation section type, especially incremental relocation scanning/writing and split-stack adjustment.

Risks:
- `SHT_REL` addend access is intentionally unsupported except for a no-error zero-return helper; callers must know whether the addend lives in section contents.
- The header assumes only `SHT_REL` and `SHT_RELA` instantiations matter.

Study notes:
- This file exists to remove duplicated `if (REL) ... else ...` logic from deeper templated code.
- Watch which accessor variant is used: `get_reloc_addend` versus `get_reloc_addend_noerror`.
