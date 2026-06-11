# Research: sources/binutils-gdb/include/vms/eobjrec.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/eobjrec.h`
- Purpose: top-level record type definitions for EVAX/extended object records.
- Important symbols: `EOBJ__C_*` assigns numeric record types for module header, end-of-module, GSD, text/relocation, debugger info, and traceback.
- Data model: `struct vms_eobjrec` is the common 4-byte prefix with `rectyp` and `size`; a disabled `subtyp` field suggests some record classes extend the common prefix.
- Integration role: this is the entry point for dispatching to `emh.h`, `egsd.h`, `etir.h`, and other VMS object record payloads.
- Risks/study notes: comments have several spelling errors, but numeric codes are the real ABI; subtype handling is intentionally omitted from the base struct.
