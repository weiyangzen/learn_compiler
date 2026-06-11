# Research: sources/bcc/src/cc/shared_table.cc

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/shared_table.cc`
- Purpose: in-process table-storage backend using a global `std::map` keyed by string paths.
- Important symbols: `SharedTableStorage`, nested iterator adapter, static `tables_`, `createSharedTableStorage()`.
- Dependencies/config: builds on `TableStorageImpl`, `TableDesc`, and a JSON map-type visitor from elsewhere.
- Integration role: one storage implementation for BCC tables, likely for non-bpffs/shared runtime bookkeeping within a process.
- Risks: global static state means process-wide sharing, no synchronization, and lifetime/order concerns across modules. Duplicate insertions are rejected by name only.
