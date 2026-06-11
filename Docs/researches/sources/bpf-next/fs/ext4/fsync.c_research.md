# Research: sources/bpf-next/fs/ext4/fsync.c

Source group: `group-003570-09e68ec79afb`
Grouped report: `Docs/researches/groups/group-003570-09e68ec79afb_research.md`

## `sources/bpf-next/fs/ext4/fsync.c`
- Purpose: implements `ext4_sync_file`, including no-journal fsync, journal-backed fsync, parent-directory syncing for newly created files, and barrier/flush decisions.
- Important symbols/configuration: `ext4_sync_parent`, `ext4_fsync_nojournal`, `ext4_fsync_journal`, `ext4_sync_file`; journaled regular files prefer `ext4_fc_commit`, while non-regular files force full commit via `ext4_force_commit`.
- Dependencies: generic writeback helpers, block flush helpers, ext4 metadata-buffer machinery (`mmb_*`), JBD2 transaction IDs (`i_datasync_tid`, `i_sync_tid`), and the fast-commit implementation.
- Integration role: this is where VFS fsync/fdatasync semantics are turned into ext4 durability actions. It is also the callsite that makes fast commit user-visible for regular files.
- Risks: barrier handling is conditional on whether the journal transaction already implies a data barrier; getting this wrong affects durability ordering. The no-journal path’s recursive parent syncing is unusual but required to avoid losing fresh dentries after crashes.
- Study notes: the journaled path is short because data writeback is delegated to generic helpers and metadata durability is delegated to JBD2/fast commit. The regular-file restriction for fast commit is explicit here.
