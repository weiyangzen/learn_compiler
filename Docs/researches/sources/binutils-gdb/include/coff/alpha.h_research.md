# Research: sources/binutils-gdb/include/coff/alpha.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/alpha.h`
- Purpose and integration: Alpha ECOFF external-format header. It defines Alpha-specific file, optional, section, relocation, and debug-symbol external layouts used by swapping/parsing code.
- Important symbols and risks: `ALPHA_ECOFF_BADMAG`, custom 64-bit `external_filehdr`/`external_aouthdr`/`external_scnhdr`, packed relocation bit masks, relocation enums like `ALPHA_R_GPRELHIGH`, and many debug-record layouts (`hdr_ext`, `fdr_ext`, `pdr_ext`, `sym_ext`, `ext_ext`, `opt_ext`). It depends on `coff/ecoff.h`; the relocation macros explicitly assume little-endian Alpha, and the bit packing is dense and easy to mishandle.
