# Research: sources/bcc/src/cc/bcc_zip.h

Source group: `group-000072-200bd83a6944`
Grouped report: `Docs/researches/groups/group-000072-200bd83a6944_research.md`

## `sources/bcc/src/cc/bcc_zip.h`
- Purpose: public C interface for the ZIP helper implemented in `bcc_zip.c`.
- Important symbols/configuration: opaque `bcc_zip_archive`; `bcc_zip_entry` exposes compression method, non-NUL-terminated name, raw data pointer, data length, and archive-relative `data_offset`.
- Dependencies/integration: intended for BCC subsystems that need to inspect archive-contained artifacts, especially Android packaging conventions.
- Risks: API exposes pointers directly into an `mmap`ed archive, so entry data lifetime is tied to the archive handle; comments clearly state feature exclusions but the type system does not enforce them.
- Study notes: `open_and_find()` bakes in the `"!/"` path convention rather than separating archive parsing from path parsing.
