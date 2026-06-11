# Research: sources/binutils-gdb/include/coff/pe.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/pe.h`
- Purpose and integration: PE/PE+ external-format definitions on top of COFF. It covers PE file/dll/section flags, machine/subsystem ids, long filenames, combined DOS+NT headers, PE32/PE32+ optional headers, bigobj records, x64 unwind metadata, and CodeView debug records.
- Important symbols and risks: `IMAGE_FILE_*`, `IMAGE_DLL_*`, `IMAGE_SCN_*`, `external_PEI_*hdr`, `PEAOUTHDR`, `PEPAOUTHDR`, bigobj `external_ANON_OBJECT_HEADER_BIGOBJ`, unwind structs like `pex64_unwind_info`, and `CV_INFO_PDB70`/`PDB20`. This header mirrors a large Microsoft ABI surface; field widths, packing, and PE32 vs PE32+ differences are all critical.
