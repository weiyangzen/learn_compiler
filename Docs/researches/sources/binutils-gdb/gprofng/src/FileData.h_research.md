# Research: sources/binutils-gdb/gprofng/src/FileData.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/FileData.h`
- Purpose: `Histable` subtype for per-file, per-virtual-FD, or per-I/O-callstack aggregation. Stores cumulative read/write/other/error timings, byte counts, descriptor metadata, and size-bucket statistics.
- Important symbols: virtual FD constants (`VIRTUAL_FD_*`), display names (`<stdin>`, `<stdout>`, `<Total>`), filesystem type buffer `fsType[FSTYPESZ]`, and byte bucket thresholds from `_1KB` through `_10TB`.
- Key API: `addReadEvent`, `addWriteEvent`, `addOtherEvent`, `addErrorEvent`; setters for descriptor lists and virtual FD lists; `setReadStat`/`setWriteStat` for distribution stats; `get_type()` and `get_addr()` identify the object to histogram infrastructure.
- Dependencies: `Histable`, `Vector`, `gp-time.h` `hrtime_t`, and `data_pckts.h` enums like `FileSystem_type`.
- Integration role: backing record for `IOActivity`, and special-cased by `Hist_data::sort_compare` for name/index sorting.
- Risks/study notes: ownership is raw-pointer-heavy (`char*`, `Vector*`); implementation of `init`, copy constructor, and stat-bucket methods is elsewhere and determines reset/copy semantics.
