# Research: sources/bpf-next/fs/ocfs2/dir.h

Source group: `group-003640-fa5feafd395d`
Grouped report: `Docs/researches/groups/group-003640-fa5feafd395d_research.md`

## `sources/bpf-next/fs/ocfs2/dir.h`
Public directory-manipulation API and shared lookup result container. `struct ocfs2_dir_lookup_result` bundles the unindexed leaf, indexed root/leaf, chosen dx entry, hash info, and free-list predecessor so later add/delete/update paths can avoid repeating lookup work. This header is the handoff contract between namei-like callers and the heavy directory engine in `dir.c`. Risk/study note: callers must free all held buffers with `ocfs2_free_dir_lookup_result()` and respect that different fields are valid for inline, extent, and indexed-directory cases.
