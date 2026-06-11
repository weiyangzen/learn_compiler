# Research: sources/bpf-next/fs/nilfs2/dat.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/dat.c`
- Purpose/integration: implements the DAT (disk address translation) metadata file that maps virtual block numbers to physical blocks and records lifetime ranges (`de_start`, `de_end`).
- Key symbols/deps: allocation/update lifecycle functions (`nilfs_dat_prepare_alloc/start/end/update` with matching commit/abort), translation APIs `nilfs_dat_translate()`, `nilfs_dat_move()`, `nilfs_dat_mark_dirty()`, and inode construction `nilfs_dat_read()`. Built on `nilfs_palloc_*`, MDT shadow-map support, and local folio mapping of `struct nilfs_dat_entry`.
- Risks/study notes: `nilfs_dat_move()` uses frozen buffers/shadow mapping so readers do not observe uncommitted physical addresses; that is a central consistency mechanism. Many bad states are treated as corruption (`-EINVAL` or logged critical errors), especially impossible lifetimes or zero block numbers.
