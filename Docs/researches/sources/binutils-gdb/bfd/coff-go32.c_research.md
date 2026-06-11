# Research: sources/binutils-gdb/bfd/coff-go32.c

Source group: `group-000089-65b269c14d32`
Grouped report: `Docs/researches/groups/group-000089-65b269c14d32_research.md`

## `sources/binutils-gdb/bfd/coff-go32.c`
- Purpose: DJGPP-specific i386 COFF backend customization layered on top of `coff-i386.c`.
- Important symbols/configuration: compile-time feature defines enable long section names, GNU linkonce support, and long filenames; `COFF_SECTION_ALIGNMENT_ENTRIES` hard-codes section alignment policy; `_bfd_go32_mkobject`, `_bfd_go32_swap_scnhdr_in`, `_bfd_go32_swap_scnhdr_out` override object and section-header behavior.
- Dependencies: includes `coff-i386.c` after redefining `coff_mkobject` and section-header swap hooks; depends on generic COFF macros like `GET_SCNHDR_*` and `PUT_SCNHDR_*`.
- Integration role: reuses the generic i386 COFF backend but adjusts object creation and section-header encoding for DJGPP conventions.
- Behavior details: `_bfd_go32_mkobject()` allocates `coff_data_type`, marks `go32 = true`, and enables long section names from backend info. Section-header swap code packs/unpacks line-number counts differently for executables, sharing the PE-style overflow scheme where `.text` uses `s_nreloc` high bits to extend `s_nlnno`.
- Risks: executable/non-executable behavior branches on `.text` by name and `EXEC_P`; line-number overflow sets `bfd_error_file_truncated` and returns `0`; relocation overflow is signaled indirectly via `IMAGE_SCN_LNK_NRELOC_OVFL`.
- Study notes: this file is mostly format-encoding policy. Read it as “i386 COFF plus DJGPP-specific SCNHDR quirks,” not as an independent backend.
