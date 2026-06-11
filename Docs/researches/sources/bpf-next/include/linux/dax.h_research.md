# Research: sources/bpf-next/include/linux/dax.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/dax.h`
- Purpose: public API for DAX devices and filesystem/block-layer DAX helpers.
- Important symbols/config: `struct dax_operations`, `struct dax_holder_operations`, `enum dax_access_mode`; lifecycle helpers (`alloc_dax`, `put_dax`, `kill_dax`), FS-DAX attachment (`fs_dax_get_by_bdev`, `fs_dax_get`, `fs_put_dax`), layout-breaking APIs, iomap helpers (`dax_iomap_rw`, `dax_iomap_fault`), and low-level copy/flush/direct-access helpers.
- Dependencies/integration: integrates filesystem, block, MM, iomap, poison recovery, and pmem-style direct mapping. Extensive `CONFIG_DAX`, `CONFIG_FS_DAX`, `CONFIG_BLOCK`, and `CONFIG_DEV_DAX_HMEM_DEVICES` gates provide either full APIs or inline stubs.
- Risks/study notes: behavior changes materially under config gates; many helpers silently degrade to `NULL`, `0`, or `-EOPNOTSUPP`, so callers must not assume DAX support exists. There is a visible prototype mismatch in the disabled `dax_layout_busy_page_range()` stub (`pgoff_t start, pgoff_t nr_pages`) versus the enabled declaration (`loff_t start, loff_t end`), worth checking in implementation/call sites. The header also encodes subtle sync semantics: `MAP_SYNC` support depends on both inode DAX state and `dax_synchronous()`.
