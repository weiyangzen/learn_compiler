# Research: sources/bpf-next/fs/orangefs/dir.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/dir.c`
- Purpose: OrangeFS directory enumeration with incremental, token-based readdir data streamed from userspace and cached in per-file linked “parts”.
- Important symbols: `struct orangefs_dir`, `do_readdir()`, `parse_readdir()`, `orangefs_dir_more()`, `fill_from_part()`, `orangefs_dir_iterate()`, `orangefs_dir_llseek()`.
- Dependencies: `READDIR` op protocol, bufmap readdir slot allocator, `struct orangefs_readdir_response_s` trailer header from `downcall.h`, VFS `dir_context` emission helpers.
- Integration role: translates OrangeFS readdir trailers into VFS directory entries while preserving resumable offsets. `ctx->pos` encodes part number plus byte offset within part.
- Risks: parser trusts trailer encoding layout and returns `-EIO` on malformed offsets/data; linked parts can accumulate until release or seek-backward reset; llseek invalidation resets cached parts only for absolute seeks before current end marker.
- Study notes: part zero is synthetic for `.` and `..`; actual server data starts at position `1 << PART_SHIFT`. The code is worth studying for custom directory offset encoding.
