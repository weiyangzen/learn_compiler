# Research: sources/binutils-gdb/bfd/libxcoff.h

Source group: `group-000140-afe64ddafadb`
Grouped report: `Docs/researches/groups/group-000140-afe64ddafadb_research.md`

## `sources/binutils-gdb/bfd/libxcoff.h`
- Private XCOFF backend header defining the XCOFF-specific backend vtable, relocation machinery, DWARF/XCOFF section-name mapping, and stub-generation support used by the AIX-style XCOFF linker/loader path.
- Important symbols/configuration: `struct xcoff_backend_data_rec` embeds `bfd_coff_backend_data` and adds loader-header/symbol/reloc swap hooks, magic/machine metadata, descriptor/glink/stub code templates, loader-version details, overflow policies, runtime-init generation, and csect creation hooks. Macros like `bfd_xcoff_magic_number`, `bfd_xcoff_swap_ldhdr_in`, `bfd_xcoff_loader_symbol_offset`, and `bfd_xcoff_glink_code_size` are the primary accessors.
- Integration role: this is the format-specific extension point for XCOFF beyond generic COFF. It governs loader-section encoding, dynamic relocation howtos, csect handling, line/reloc overflow policy differences between XCOFF32 and XCOFF64, and linker-created stub code. The exported arrays `xcoff_calculate_relocation[]` and `xcoff_complain_overflow[]` show relocation handling is table-driven.
- Dependencies: `hidden.h`, COFF/XCOFF internal structs (`internal_ldhdr`, `internal_ldsym`, `internal_ldrel`, `internal_syment`, `xcoff_loader_info`), generic BFD link/reloc types, and `xcoff_data()` from COFF-layer headers.
- Risks: many semantics vary by XCOFF32 vs XCOFF64 (`bfd_xcoff_is_xcoff32/64`, loader offsets, overflow rules); backend-supplied glink/stub code arrays are raw instruction templates and must match relocation fixups exactly; magic-number checks and loader-version handling are central format gates.
- Study notes: treat XCOFF as “COFF plus loader/csect/TOC machinery.” The most useful reading path is backend_data accessors, then relocation function types, then `xcoff_dwsect_names` and stub helpers to understand how debug sections and linker-generated call stubs are represented.
