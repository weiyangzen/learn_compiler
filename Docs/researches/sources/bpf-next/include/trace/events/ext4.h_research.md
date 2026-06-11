# Research: sources/bpf-next/include/trace/events/ext4.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/ext4.h`
- Purpose: large ext4 tracepoint header defining ftrace events for inode lifecycle, writeback, delayed allocation, mballoc, extent conversion/removal, extent-status cache, fast-commit, fsmap, shutdown, and error paths.
- Important symbols/config: `TRACE_SYSTEM ext4`; formatting helpers like `show_mballoc_flags`, `show_map_flags`, `show_mflags`, `show_extent_status`, `show_fc_reason`, `show_criteria`; many `DECLARE_EVENT_CLASS` templates reused by `DEFINE_EVENT`; `EXT4_I(inode)` exposes ext4-private inode fields in traces.
- Dependencies/integration: depends on kernel tracepoint machinery plus ext4-private structs and helpers such as `ext4_map_blocks`, `extent_status`, `ext4_extent`, `EXT4_SB()`, `ext4_ext_pblock()`, `ext4_es_status()`. This file is the user-visible tracing surface for many ext4 internals.
- Risks/study notes: trace print formats are effectively ABI for tooling; enum/string helpers must stay aligned with ext4 flag values; many events dereference deep object graphs (`inode->i_mapping`, `folio->mapping`, `handle->h_transaction`), so call sites must guarantee lifetime/nonnull invariants. Study by grouping events into inode ops, write path, allocator, extent tree, ES cache, and fast-commit telemetry.
