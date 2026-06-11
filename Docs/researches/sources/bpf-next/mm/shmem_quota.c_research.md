# Research: sources/bpf-next/mm/shmem_quota.c

Source group: `group-004016-c6160793c0a7`
Grouped report: `Docs/researches/groups/group-004016-c6160793c0a7_research.md`

## `sources/bpf-next/mm/shmem_quota.c`
- Purpose: implements an in-memory quota format (`QFMT_SHMEM`) for tmpfs, preserving quota limits without backing files.
- Important symbols: `struct quota_id` stores per-ID limits in an rb-tree; `shmem_read_file_info()` allocates the tree and grace/default limits; `shmem_acquire_dquot()` materializes or creates entries; `shmem_release_dquot()` persists limits back or deletes empty/fake entries; `shmem_quota_format` and `shmem_quota_operations` are the integration points.
- Dependencies and integration: relies on generic quota infrastructure (`dquot`, `quota_info`, `mem_dqinfo`) but replaces persistent-file behavior with `dqi_priv` pointing to an rb-tree. It is enabled by `shmem.c` via `shmem_enable_quotas()` and registered from `shmem_init()`.
- Risks: quota state durability exists only in memory, so shrink/drop behavior must not lose live limit data. The code serializes tree access with `dqio_sem` plus per-dquot locking; mistakes here would corrupt limit persistence or race with `dqget()/dqput()`. `shmem_is_empty_dquot()` also bakes in tmpfs-wide default hard limits from `sbinfo->qlimits`.
- Study notes: read this beside the quota paths in `shmem_inode_acct_blocks()` and superblock setup. The rb-tree is keyed by raw `qid_t` converted through `init_user_ns`, so namespace assumptions matter.
