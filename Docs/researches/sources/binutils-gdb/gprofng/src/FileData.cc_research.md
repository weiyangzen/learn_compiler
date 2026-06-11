# Research: sources/binutils-gdb/gprofng/src/FileData.cc

Source group: `group-000468-36e6591ee5a6`
Grouped report: `Docs/researches/groups/group-000468-36e6591ee5a6_research.md`

## `sources/binutils-gdb/gprofng/src/FileData.cc`
- Purpose: per-file/per-virtual-FD accumulator for I/O tracing summaries, including time, byte counts, operation counts, filesystem labeling, and size-bucket statistics for reads and writes.
- Important symbols/config: `init()` zeroes counters and initializes min/max sentinels; `setVirtualFds`, `setFileDesList`, `setFsType`, `setWriteStat`, and `setReadStat` maintain identity and histograms; `get_name()` formats either active-FD or file-centric display names based on `histType`.
- Dependencies/integration: used by `Experiment::get_iotrace_events()` to build `fDataMap`/`vFdMap` and later present I/O activity as `Histable` objects. It depends on `util.h` helpers, `Vector`, `Histable`, and `FileSystem_type` constants from its header.
- Risks: the copy constructor appears wrong in visible code: it only appends descriptors/virtual FDs when the fetched value equals `-1`, so normal entries are dropped. Naming methods sometimes return newly allocated strings and sometimes raw `fileName`, so callers must respect the surrounding ownership conventions.
- Study notes: this class is aggregation-only; it does not parse events itself. The bucket ranges in `setReadStat`/`setWriteStat` encode the size histogram taxonomy used by higher-level I/O analysis.
