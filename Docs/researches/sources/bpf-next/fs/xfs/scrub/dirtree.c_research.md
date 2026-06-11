# Research: sources/bpf-next/fs/xfs/scrub/dirtree.c

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/dirtree.c`
- Purpose: validates directory-tree structure using parent pointers, looking for loops, multiple parents, disconnected directories, and stale scan results caused by concurrent renames.
- Core model: each parent pointer out of the scanned directory becomes a `struct xchk_dirpath`; the scrubber walks each path upward toward the tree root, recording names and visited inodes in `xfarray`/`xfblob` plus `xino_bitmap`.
- Important functions: `xchk_dirtree_find_paths_to_root` builds and repeatedly re-walks paths until stable; `xchk_dirpath_walk_upwards` / `xchk_dirpath_step_up` perform the actual ascent; `xchk_dirtree_evaluate` summarizes outcomes.
- Concurrency handling: `xchk_dirtree_live_update` installs a dirent hook and invalidates scans if a concurrent directory update touches any recorded path; scans restart on `stale` instead of trusting old path data.
- Validation rules: parent pointers must reference live directories in the same tree, with matching generation numbers, nonzero link counts, and sane upward parent chains; root/self-parent/multi-parent cases are encoded as path outcomes.
- Dependencies: requires parent-pointer xattrs, directory hooks, inode locking helpers, `xfarray`/`xfblob`, inode bitmaps, and `xchk_xattr_walk`; setup enables `XCHK_FSGATES_DIRENTS`.
- Integration role: this is the structural checker that feeds dirtree repair, distinct from ordinary directory-content scrub.
- Risks: the algorithm assumes parent pointers are present and usable; zapped xattrs force incompleteness; because the VFS can move directories without parent IOLOCK coordination, correctness depends on ILOCK plus hook-based invalidation.
- Study notes: `xchk_dirtree_parentless` defines the only legitimate no-parent cases here: root directories and already-unlinked directories.
