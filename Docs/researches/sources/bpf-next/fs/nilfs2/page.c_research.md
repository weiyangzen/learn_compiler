# Research: sources/bpf-next/fs/nilfs2/page.c

Source group: `group-003624-7d8232d13751`
Grouped report: `Docs/researches/groups/group-003624-7d8232d13751_research.md`

## `sources/bpf-next/fs/nilfs2/page.c`
- Purpose: implements NILFS-specific folio/buffer-head management, especially around shadow-cache copying, dirty-state clearing, and delayed/uncommitted extent scanning.
- Important symbols: `nilfs_grab_buffer`, `nilfs_forget_buffer`, `nilfs_copy_buffer`, `nilfs_copy_dirty_pages`, `nilfs_copy_back_pages`, `nilfs_clear_dirty_pages`, `nilfs_clear_folio_dirty`, `nilfs_find_uncommitted_extent`.
- Dependencies: folio APIs, xarray page cache operations, buffer-head state bits from `page.h`, inode/bmap context from `nilfs.h`, and metadata shadowing from `mdt.h`.
- Integration role: supports rollback/shadow-map workflows, segment construction, and metadata recovery by copying or discarding page-cache state safely.
- Risks: `nilfs_copy_back_pages()` manually moves folios between address spaces via xarray operations, so mapping/nrpages/tag correctness is sensitive; `nilfs_clear_folio_dirty()` has a retry path around busy buffers and can silently return if buffers stay referenced.
- Study notes: `NILFS_BUFFER_INHERENT_BITS` defines the subset of buffer flags preserved across copies; delayed buffers (`BH_Delay`) are how `nilfs_find_uncommitted_extent()` locates uncommitted data to flush or recover.
