# Research: sources/bpf-next/fs/coda/inode.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/coda/inode.c`
Purpose: Coda superblock/mount glue, inode cache lifecycle, and basic inode ops (`getattr`, `setattr`, `statfs`). Key symbols: `coda_inode_cachep`, `coda_super_operations`, `coda_fs_context`, `coda_fs_type`, mount parsing via `fd` / legacy binary mount data, and `coda_fill_super()` which binds a `venus_comm` slot to the superblock and creates the root inode via `venus_rootfid()` + `coda_cnode_make()`. Dependencies are the Coda pseudo-device state (`coda_comms`/`venus_comm`), cache helpers, and Venus RPC helpers from other Coda files. Integration role: this is the VFS entrypoint for mounting and object lifetime; risks/study notes include strict init-namespace gating in `coda_get_tree()`, fallback-to-index-0 behavior in monolithic mount parsing for compatibility, fake `statfs()` values on RPC failure, and `coda_put_super()` destroying `vc_mutex`, which is worth tracing against remount/open lifecycle.
