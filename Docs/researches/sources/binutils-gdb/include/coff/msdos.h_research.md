# Research: sources/binutils-gdb/include/coff/msdos.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/msdos.h`
- Purpose and integration: DOS/NE/LX/PE signature and DOS-stub external header definitions. PE readers use it to parse the MZ stub and locate `e_lfanew`.
- Important symbols and risks: `IMAGE_DOS_SIGNATURE`, `IMAGE_NT_SIGNATURE`, `struct external_DOS_hdr`, and `DOS_HDR_SIZE`. The struct includes the DOS message/stub bytes, not just the strict DOS header prefix, so offset calculations must use the provided macro.
