# Research: sources/binutils-gdb/gdb/xml-syscall.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/xml-syscall.c`
- Purpose: loads syscall metadata from XML into per-architecture runtime structures and provides lookup/list APIs.
- Important symbols: stub implementations under `!HAVE_LIBEXPAT`; real mode defines `syscall_desc`, `syscall_group_desc`, and `syscalls_info`; `syscall_start_syscall` builds syscall/group objects from `<syscall>` XML; `init_syscalls_info` caches parsed results in `gdbarch`, invalidating them if `gdb_datadir` changes; exported APIs map syscall number/name/group to lists or names.
- Dependencies/integration: depends on `xml-support`, `gdbarch` storage (`gdbarch_syscalls_info`, `gdbarch_xml_syscall_file`), and filesystem lookup under `gdb_datadir`.
- Risks: failures still install an empty `syscalls_info`, so later lookups silently operate on empty data after warnings; returned name arrays are heap-allocated and must be freed by callers; group membership parsing mutates a tokenized `groups` string in-place.
- Study notes: useful example of a lightweight XML-backed cache tied to `gdbarch` rather than a global singleton.
