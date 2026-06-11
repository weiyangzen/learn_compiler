# Research: sources/bpf-next/fs/freevxfs/vxfs_extern.h

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_extern.h`
- Purpose: central cross-file prototype header for the VxFS implementation.
- Important symbols: exported VxFS helpers and operation tables such as `vxfs_bmap1()`, `vxfs_read_fshead()`, `vxfs_iget()`, `vxfs_dir_operations`, `vxfs_read_olt()`, `vxfs_aops`, `vxfs_immed_aops`, `vxfs_bread()`.
- Dependencies/integration: ties the translation units together without exposing implementation details to the rest of VFS.
- Risks: none by itself; serves as the dependency map for the module.
- Study notes: useful index for navigating the module’s control flow from mount (`read_olt`, `read_fshead`) to inode/data operations.
