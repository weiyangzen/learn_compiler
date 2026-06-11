# Research: sources/binutils-gdb/gdb/rs6000-aix-tdep.h

Source group: `group-000350-96c61ca2b844`
Grouped report: `Docs/researches/groups/group-000350-96c61ca2b844_research.md`

## `sources/binutils-gdb/gdb/rs6000-aix-tdep.h`
Purpose: Minimal public declaration header for AIX-specific shared-library XML conversion.

Important symbols/configuration:
- Declares `rs6000_aix_ld_info_to_xml(struct gdbarch *, const gdb_byte *, gdb_byte *, ULONGEST, ULONGEST, int)`.

Dependencies:
- Relies on GDB core types being visible before inclusion: `gdbarch`, `gdb_byte`, `ULONGEST`.

Integration role:
- Allows other GDB code to reuse the AIX `ld_info` to XML conversion routine without exposing the rest of `rs6000-aix-tdep.c`.

Risks:
- The header exports only one function, so consumers must already understand buffer ownership and the `close_ldinfo_fd` behavior from implementation/comments.
- No forward comments about XML schema or `ldi_buf` format beyond the function name.

Study notes:
- This header confirms the `ld_info` XML conversion is intended as cross-file API surface; everything else in the `.c` file is internal.
