# Research: sources/bpf-next/fs/vboxsf/file.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/vboxsf/file.c`
Purpose: regular-file and symlink operations for `vboxsf`, including host-handle lifecycle, buffered read/write hooks, mmap setup, and symlink target retrieval.

- Important symbols: `struct vboxsf_handle` tracks host handle/root/access flags with `kref`; `vboxsf_file_open()` maps Linux open flags into `SHFL_CF_*`; `vboxsf_release_sf_handle()` and `vboxsf_handle_release()` close host handles; `vboxsf_reg_fops` and `vboxsf_reg_aops` define the regular-file behavior; `vboxsf_get_link()` implements symlink reads.
- Dependencies: generic page cache helpers (`generic_file_read_iter`, `simple_write_begin`, `filemap_*`), host RPC wrappers (`vboxsf_read`, `vboxsf_write`, `vboxsf_close`, `vboxsf_readlink`), and inode metadata helpers from `utils.c`.
- Integration role: attaches host-backed IO to Linux pagecache/mmap infrastructure. Writeback can use any open writable host handle attached to the inode, and close paths flush guest cache so host-side readers observe changes.
- Risks: coherency with host-side mutation is intentionally weak; comments state only open-time revalidation is guaranteed. `vboxsf_write_end()` uses `kmap(&folio->page)`, so the code still assumes page-based folios there. Writeback fails with `-EBADF` if no writable handle exists. Multiple open handles on one inode require list/refcount discipline.
- Study notes: understand the split between direct write-through in `write_end()` and later writeback in `writepages()`. The mount chooses simple semantics rather than strong cache invalidation.
