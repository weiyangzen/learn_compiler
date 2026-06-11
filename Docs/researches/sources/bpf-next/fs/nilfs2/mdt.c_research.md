# Research: sources/bpf-next/fs/nilfs2/mdt.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/mdt.c`
- Purpose/integration: generic metadata-file layer used by DAT/CPFILE/IFILE/SUFILE-like files. It provides block read/create/find/delete/forget, writeback behavior, entry-size bookkeeping, and shadow-map/frozen-buffer support for copy-on-write safety.
- Key symbols/deps: `nilfs_mdt_get_block()/find_block()/delete_block()/forget_block()`, `nilfs_mdt_init()/clear()/destroy()`, `nilfs_mdt_set_entry_size()`, `nilfs_mdt_setup_shadow_map()`, `nilfs_mdt_save_to_shadow_map()`, `nilfs_mdt_freeze_buffer()`, `nilfs_mdt_get_frozen_buffer()`, `nilfs_mdt_restore_from_shadow_map()`, `nilfs_mdt_clear_shadow_map()`. Depends on generic bmap APIs, NILFS transactions, dirty-page copy helpers, and tracepoints.
- Risks/study notes: shadow-map support is crucial for metadata updates that must hide uncommitted block-number changes from readers. Block creation reads and writes are deliberately buffer-head based; `nilfs_mdt_writeback()` mostly redirties pages and defers real persistence to segment construction.
