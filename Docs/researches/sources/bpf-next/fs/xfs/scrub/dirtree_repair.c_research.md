# Research: sources/bpf-next/fs/xfs/scrub/dirtree_repair.c

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/dirtree_repair.c`
- Purpose: repairs directory-tree structural problems by deleting unwanted incoming directory links to the target directory and optionally reattaching it to the orphanage.
- Decision logic: `xrep_dirtree_decide_fate` evaluates path outcomes from `dirtree.c` and chooses whether to delete all paths, keep one good/suspect path, or request orphanage adoption.
- Unlink path repair: `xrep_dirtree_delete_path` prepares the first path step, drops scan resources, and calls `xrep_dirtree_unlink`, which removes the parent dirent, fixes link counts, updates dotdot when needed, removes the parent pointer, fires dirent hooks, and purges the dcache entry.
- Adoption path: `xrep_dirtree_move_to_orphanage` and `xrep_dirtree_adopt` coordinate orphanage locking, transaction allocation, live-update-visible faux path creation, and `xrep_adoption_move`.
- Concurrency model: like the scrubber, repair treats `stale` as authoritative and restarts scans when live updates invalidate recorded paths.
- Dependencies: uses orphanage/adoption helpers, dir update hooks, readdir/path storage shared with `dirtree.h`, common transaction helpers, and parent-pointer removal APIs.
- Integration role: this is the corrective counterpart to `dirtree.c`; it consumes recorded path state rather than rescanning directory data itself.
- Risks: deletion/adoption requires careful IOLOCK/ILOCK ordering across parent, child, and orphanage; if path data become stale mid-repair, work aborts and restarts; correctness assumes link-count scrub/repair has already run or will not be contradicted.
- Study notes: the repair only acts on links pointing to `sc->ip`; it does not attempt broader graph surgery higher in the ancestor chain.
