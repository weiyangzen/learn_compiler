# Research: sources/bpf-next/fs/jffs2/write.c

Source group: `group-003598-08c7815d2328`
Grouped report: `Docs/researches/groups/group-003598-08c7815d2328_research.md`

## `sources/bpf-next/fs/jffs2/write.c`
- Purpose: create and persist inode/data/dirent updates, including inode creation, regular-file range writes, link/unlink dirent operations, and write retry handling.
- Important symbols: `jffs2_do_new_inode()`, `jffs2_write_dnode()`, `jffs2_write_dirent()`, `jffs2_write_inode_range()`, `jffs2_do_create()`, `jffs2_do_unlink()`, `jffs2_do_link()`.
- Key behavior: reserves flash space first, fills raw node headers and CRCs, compresses file data before writing, retries failed writes with fresh reservations, and converts successful writes into `full_dnode` / `full_dirent` structures linked into in-memory inode state.
- Dependencies: reservation/allocation from `nodemgmt.c`, flash write wrappers from `writev.c`/`wbuf.c`, compression API, security/ACL initialization, inode semaphores, and dirent/fragtree list helpers.
- Integration role: primary mutation path from VFS-level operations down to on-flash JFFS2 node creation.
- Risks: correctness depends on synchronizing `highest_version`, obsolete-node marking, and reservation completion; write retry paths temporarily drop locks and reacquire space, which is easy to get wrong.
- Study notes: the split between `jffs2_write_dnode()` / `jffs2_write_dirent()` and the higher-level create/unlink/link helpers is the cleanest way to understand mutation flow.
