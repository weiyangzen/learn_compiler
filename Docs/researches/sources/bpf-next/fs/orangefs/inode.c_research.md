# Research: sources/bpf-next/fs/orangefs/inode.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/inode.c`
- Purpose: inode/address-space implementation for OrangeFS, including writeback, buffered/direct I/O cache interaction, setattr/getattr/permission logic, and inode instantiation.
- Important symbols: `orangefs_writepages()`, `orangefs_readahead()`, `orangefs_read_folio()`, `orangefs_write_begin()/write_end()`, `orangefs_direct_IO()`, `orangefs_page_mkwrite()`, `orangefs_setattr()`, `orangefs_getattr()`, `orangefs_iget()`, `orangefs_new_inode()`.
- Dependencies: OrangeFS direct I/O helper from `file.c`, ACL/xattr helpers, inode cache/ref mapping, Linux folio/page-cache APIs, and server getattr/setattr/truncate RPCs.
- Integration role: maintains page-cache coherency while tracking per-folio write ownership/ranges (`orangefs_write_range`), maps OrangeFS object references to VFS inodes, and wires proper inode/file ops based on server mode.
- Risks: writeback logic depends on folio private metadata being correct; invalidate/launder paths have several WARN/BUG sites for unexpected dirty/private states; truncate changes local page cache before server RPC success; direct I/O and buffered I/O coexist through custom aops.
- Study notes: `orangefs_write_range` is central for delayed writeback semantics and ownership tracking. `orangefs_iget()` uses `iget5_locked()` keyed by handle-derived hash plus explicit ref comparison.
