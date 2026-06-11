# Research: sources/binutils-gdb/bfd/elf32-epiphany.c

Source group: `group-000104-f9d1a99803eb`
Grouped report: `Docs/researches/groups/group-000104-f9d1a99803eb_research.md`

## `sources/binutils-gdb/bfd/elf32-epiphany.c`

- Purpose: 32-bit Epiphany ELF backend with relocation definitions, final relocation application, and a placeholder multi-pass section relaxer.
- Important symbols/config:
  - `epiphany_elf_howto_table[]` defines the relocation encodings; the `AHOW` macro compresses repetitive howto initialization.
  - `epiphany_reloc_type_lookup()` and `epiphany_reloc_name_lookup()` expose table lookup.
  - `epiphany_elf_relax_section()` manages a stateful page-by-page relaxation pass, but the actual page relaxation call is compiled out with `#if 0`.
  - `epiphany_final_link_relocate()` customizes `HIGH`, `LOW`, `SIMM11`, and `IMM11` packing before falling back to generic relocation.
  - `epiphany_elf_relocate_section()` is the backend’s final relocation driver.
- Dependencies: core BFD ELF headers, `elf/epiphany.h`, and `libiberty.h`.
- Integration role:
  - Registers relocation lookup, RELA howto decoding, relocation execution, relaxation, and GC capability for the little-endian Epiphany target.
  - Uses `elf_symbol_leading_char '_'`, which is notable target configuration.
- Risks:
  - Relaxation logic is stateful (`first_section`, `search_addr`, `page_start`, `page_end`, `pass`, `new_pass`, `changed`) and incomplete because the real page transformer is disabled.
  - Some relocation names in the howto table appear copy-pasted incorrectly for `R_EPIPHANY_16_PCREL` and `R_EPIPHANY_32_PCREL`.
  - `ELF_MAXPAGESIZE` is set despite the comment saying “No pages on the EPIPHANY”, so this is a toolchain convention rather than hardware paging.
- Study notes:
  - For relocation semantics, focus on `epiphany_final_link_relocate()`.
  - For linker optimization behavior, note that the relax pass is scaffolding more than finished implementation in the visible code.
