# Research: sources/binutils-gdb/include/vms/egsd.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/egsd.h`
- Purpose: defines the on-disk envelope for Alpha VMS Extended Global Symbol Directory records plus the per-entry prefix.
- Important symbols: `EGSD__C_*` enumerates entry kinds (`PSC`, `SYM`, `IDC`, `SPSC`, `SYMV`, `SYMM`, `SYMG`); `EGSD__K/C_ENTRIES` encode the byte offset of the first entry.
- Data model: `struct vms_egsd` is a record header (`rectyp`, `recsiz`, 4-byte alignment pad) followed by variable entries; `struct vms_egsd_entry` gives the common two-field entry prefix (`gsdtyp`, `gsdsiz`).
- Integration role: other VMS symbol/psect record structs in this directory are the payloads identified by `gsdtyp`.
- Risks/study notes: all numeric fields are raw byte arrays, so callers must do explicit endianness/width conversion; layout depends on external record parsing rather than `sizeof`.
