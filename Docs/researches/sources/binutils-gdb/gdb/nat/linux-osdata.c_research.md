# Research: sources/binutils-gdb/gdb/nat/linux-osdata.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/linux-osdata.c`
- Purpose: implements Linux “info os” data collection by scraping `/proc` and `/sys`, then serializing snapshots as XML.
- Important symbols/configuration: per-domain snapshotters for processes, process groups, threads, CPUs, file descriptors, sockets, SysV IPC, and modules; `osdata_table`; `common_getter`; exported `linux_common_xfer_osdata`; helper `linux_common_core_of_thread`.
- Dependencies/integration: depends heavily on procfs/sysfs formats, `linux_proc_get_stat_field`, passwd/group/name service APIs, and XML helpers like `string_xml_appendf`.
- Risks/study notes: parsing is text-format fragile by design. Many helpers trust current `/proc` layouts, numeric field positions, and kernel pseudo-files. Snapshot buffers are cached per request type only until the read completes.
