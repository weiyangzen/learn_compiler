# Research: sources/bpf-next/fs/affs/symlink.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/symlink.c`
Purpose: symlink pagecache read path and symlink inode ops. Key symbols: `affs_symlink_read_folio()`, `affs_symlink_aops`, `affs_symlink_inode_operations`.
Dependencies: AFFS symlink block layout, prefix/volume strings in `affs_sb_info`, and page-based symlink helper `page_get_link`. Integration role: turns Amiga assign/volume-style symlink text into Linux-visible path text on read.
Risks: translation is lossy/heuristic, especially around repeated `/`, `:` handling, and synthetic `..` expansion. Study notes: absolute AFFS symlinks are prefixed from mount state under `symlink_lock`.
