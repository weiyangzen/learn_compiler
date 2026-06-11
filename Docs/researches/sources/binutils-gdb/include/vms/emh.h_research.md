# Research: sources/binutils-gdb/include/vms/emh.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/emh.h`
- Purpose: defines Extended Module Header record types and common record prefixes for VMS object files.
- Important symbols: `EMH__C_*` enumerates header subtypes (`MHD`, `LNM`, `SRC`, `TTL`, etc.); `struct vms_emh_common` provides `(rectyp,size,subtyp)`; `struct vms_emh_mhd` adds structure level, architecture IDs, and record size; object limits are encoded in `EOBJ__C_*`.
- Integration role: pairs with `eobjrec.h` record-type constants for EVAX object modules.
- Dependencies: no direct includes, but semantics align with object record parsing in other VMS headers.
- Risks/study notes: several payloads are only documented in comments as trailing ASCIC strings; parsers need subtype-aware variable-length decoding.
