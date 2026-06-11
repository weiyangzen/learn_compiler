# Research: sources/bpf-next/fs/ntfs3/run.c

Source group: `group-003637-db64a674b0af`
Grouped report: `Docs/researches/groups/group-003637-db64a674b0af_research.md`

## `sources/bpf-next/fs/ntfs3/run.c`
- Purpose: implementation of NTFS runlists, mapping VCN ranges to LCN ranges via an in-memory extent array and NTFS mapping-pairs pack/unpack logic.
- Important symbols/functions: private `struct ntfs_run`; `run_lookup()` binary-searches the array; `run_add_entry()` inserts/merges/splits extents; `run_truncate*`, `run_insert_range*`, `run_collapse_range()`, `run_remove_range()` mutate mappings; `run_pack()` and `run_unpack()` translate to/from on-disk packed runs; `run_unpack_ex()` optionally cross-checks allocated clusters against the volume bitmap.
- Dependencies/integration: used by attribute loading/allocation, bitmap management, and log replay. It depends on `wnd_bitmap`, `mark_as_free_ex()`, and compile-time `CONFIG_NTFS3_64BIT_CLUSTER` / `NTFS3_CHECK_FREE_CLST`.
- Risks and study notes: `run_add_entry()` has the densest logic, including recursive tail reinsertion and overlap normalization; packing/unpacking must preserve signed delta-LCN encoding and sparse-run semantics; `RUN_DEALLOCATE` is a sentinel with side effects, so callers can trigger cluster freeing during unpack.
