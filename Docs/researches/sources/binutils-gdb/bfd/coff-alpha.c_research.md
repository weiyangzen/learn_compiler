# Research: sources/binutils-gdb/bfd/coff-alpha.c

Source group: `group-000088-c1705499372f`
Grouped report: `Docs/researches/groups/group-000088-c1705499372f_research.md`

## `sources/binutils-gdb/bfd/coff-alpha.c`
- Purpose: Alpha ECOFF backend, including ECOFF/COFF swapping, Alpha-specific reloc handling, linker relocation evaluation, compressed archive support, and target definition.
- Important symbols/configuration: Alpha-specific 64-bit field access macros; `alpha_howto_table[]` covering classic and stack-machine relocations (`ALPHA_R_*`); swap/adjust helpers `alpha_ecoff_swap_reloc_in/out`, `alpha_adjust_reloc_in/out`; relocation engines `alpha_ecoff_get_relocated_section_contents` and `alpha_relocate_section`; archive extensions `ARFZMAG`, `alpha_ecoff_read_ar_hdr`, `alpha_ecoff_get_elt_at_filepos`; backend descriptor `alpha_ecoff_backend_data`; target vector `alpha_ecoff_le_vec`.
- Dependencies: BFD link layer, COFF/ECOFF internals and swap headers, generic archive support, in-memory iovec for decompressed archive members.
- Integration role: full backend for little-endian Alpha ECOFF objects and archives. It mixes generic ECOFF machinery with Alpha-only relocation semantics, GP management, special `.pdata` sizing rules, and OSF/1 archive compression support.
- Risks: relocation semantics are complex and stateful: GP-relative behavior, multi-GP warnings, special meaning overloaded into `addend`, and a small relocation stack (`RELOC_STACKSIZE` 10); compressed archive elements are fully decompressed into memory, which can be costly; several unsupported/ambiguous cases fall back to warnings or `bfd_reloc_notsupported`.
- Study notes: start with `alpha_howto_table`, then the swap/adjust routines, then the two relocation paths (`get_relocated_section_contents` for generic use and `alpha_relocate_section` for linking). The archive decompression path is self-contained and worth reading separately from relocation logic.
