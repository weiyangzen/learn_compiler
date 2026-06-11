# Research: sources/bpf-next/include/uapi/linux/coff.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/coff.h`
Purpose: COFF object-format layout definitions for Linux/i386, including endian-safe field extraction macros and object/section/symbol records. Important symbols: `COFF_SHORT_*`, `COFF_LONG_*`, `struct COFF_filehdr`, `COFF_AOUTHDR`, `struct COFF_scnhdr`, symbol/aux/reloc structs, and many magic/flag constants like `COFF_I386MAGIC`, `COFF_STYP_*`. Dependencies/integration: standalone binary-format ABI used by loaders/tools that parse raw COFF bytes without assuming native struct packing. Risks/study notes: structs intentionally use `char[]` fields to avoid alignment/endian issues, so consumers must always decode via macros; comments warn that “optional” headers are effectively mandatory on Linux.
