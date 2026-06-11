# Research: sources/binutils-gdb/bfd/coff-z80.c

Source group: `group-000091-d5e6fa957af8`
Grouped report: `Docs/researches/groups/group-000091-d5e6fa957af8_research.md`

## `sources/binutils-gdb/bfd/coff-z80.c`
- Purpose: BFD COFF backend for Z80, with custom 16-bit-style relocation application logic for byte/word fragments, 24-bit immediates, JR branches, and big-endian 16-bit immediates.
- Important symbols/configuration: `howto_table[]` couples `bfd_reloc_code_real_type` values with concrete `HOWTO` records; `rtype2howto`, `coff_z80_reloc_type_lookup`, and `coff_z80_reloc_name_lookup` translate among BFD codes, strings, and file `r_type`; `extra_case` is the real architecture-specific linker path, applying relocations directly for `R_OFF8`, `R_JR`, `R_BYTE*`, `R_WORD*`, `R_IMM24`, `R_IMM16BE`, etc.
- Dependencies: Uses `coff/z80.h` for relocation constants and `bfd_coff_reloc16_*` helpers supplied through generic COFF support.
- Integration role: Hooks `coff_reloc16_extra_cases`, `bfd_coff_reloc16_get_relocated_section_contents`, and `bfd_coff_reloc16_relax_section` into the standard COFF backend to support Z80-specific relocation encoding and relaxation.
- Risks: `extra_case` must manually enforce bounds and signed ranges; branch calculations depend on precise `dot` computation from output offsets/vmas; name lookup assumes `howto.name` is valid for every table row, which is true here but fragile if the table changes.
- Study notes: Unlike larger backends, most interesting behavior is concentrated in `extra_case`; that function is the effective relocation ABI for linked Z80 output.
