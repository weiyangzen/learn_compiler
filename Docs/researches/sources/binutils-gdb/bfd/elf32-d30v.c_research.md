# Research: sources/binutils-gdb/bfd/elf32-d30v.c

Source group: `group-000104-f9d1a99803eb`
Grouped report: `Docs/researches/groups/group-000104-f9d1a99803eb_research.md`

## `sources/binutils-gdb/bfd/elf32-d30v.c`

- Purpose: 32-bit D30V ELF backend focused on custom relocation application for D30V instruction encodings, with both REL and RELA howto decoding.
- Important symbols/config:
  - `bfd_elf_d30v_reloc()` handles the unusual 32-bit reloc spanning two 32-bit instruction words and can rewrite out-of-range PC-relative branches as absolute.
  - `bfd_elf_d30v_reloc_21()` handles packed 6/12/18-bit field relocations used by several PC-relative forms.
  - `elf_d30v_howto_table[]` defines all relocation encodings and wires special handlers directly into `special_function`.
  - Separate `d30v_info_to_howto_rel()` and `d30v_info_to_howto_rela()` support both relocation formats.
- Dependencies: core BFD/ELF headers and `elf/d30v.h`.
- Integration role:
  - Primarily provides relocation decode/application tables; unlike more complex backends, it does not define custom `relocate_section` or dynamic-link hooks.
  - Target registration happens through the trailing macro block and `elf32-target.h`.
- Risks:
  - Overflow/range handling is handwritten and instruction-format-specific.
  - The reloc handlers mix generic ELF relocation flow with custom instruction packing, so bitfield mistakes would corrupt emitted code silently.
  - No GC/dynamic relocation support is visible here; behavior relies heavily on generic backend defaults.
- Study notes:
  - Start with `bfd_elf_d30v_reloc()` and `bfd_elf_d30v_reloc_21()` to understand why this backend needs custom `special_function` handlers instead of a custom section relocator.
