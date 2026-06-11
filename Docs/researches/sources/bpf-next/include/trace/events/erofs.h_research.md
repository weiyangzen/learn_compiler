# Research: sources/bpf-next/include/trace/events/erofs.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/erofs.h`
- Purpose: EROFS tracepoints for lookup, inode fill, folio reads, readahead, and map-blocks entry/exit.
- Important symbols/configuration: helper macros `show_dev`, `show_file_type`, `show_map_flags`, and `show_mflags` make compressed EROFS-specific state readable; `erofs_map_blocks_exit` records both logical/physical offsets and mapping-result flags.
- Dependencies: `linux/tracepoint.h`, `linux/fs.h`; relies on EROFS helpers/macros like `EROFS_I`, `erofs_iloc`, `erofs_blknr`, `erofs_blkoff`, and `struct erofs_map_blocks`.
- Integration role: instruments core readonly filesystem lookup/read/mapping paths, especially block mapping translation.
- Risks: `show_file_type()` only distinguishes `0`/`1` as `"FILE"`/`"DIR"` based on `S_ISDIR`, so it is intentionally lossy. Formatting uses device major/minor and nid heavily, which are the main stable identities here.
- Study notes: `map_blocks` entry/exit are the most information-dense events and likely the primary ones for tracing data layout issues.
