# Research: sources/bpf-next/fs/nilfs2/cpfile.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/cpfile.c`
- Purpose/integration: manages the checkpoint metadata file: create/finalize/read checkpoint entries, delete checkpoints, traverse checkpoint/snapshot info, toggle snapshot mode, and report checkpoint statistics.
- Key symbols/deps: block/entry math helpers (`nilfs_cpfile_get_blkoff()`, `..._get_offset()`), accessors around `nilfs_mdt_get_block()/find_block()/delete_block()`, and public flows like `nilfs_cpfile_read_checkpoint()`, `create/finalize/delete_*()`, `get_cpinfo()`, `change_cpmode()`, `get_stat()`. Depends on MDT entry geometry, `nilfs_root`, snapshot linked-list fields in on-disk checkpoint/header records, and common inode import/export helpers.
- Risks/study notes: correctness depends on `mi_sem` locking and careful header/checkpoint list updates. Snapshot maintenance is a linked-list edit across header and checkpoint entries; corruption paths are converted to `-EIO`. Deletion skips snapshots and may punch empty checkpoint blocks.
