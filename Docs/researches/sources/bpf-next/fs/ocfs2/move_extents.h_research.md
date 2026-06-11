# Research: sources/bpf-next/fs/ocfs2/move_extents.h

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/move_extents.h`
- Purpose: public prototype for move-extents ioctl handling.
- Important symbols/config: exports `ocfs2_ioctl_move_extents()`.
- Dependencies/integration: called from `ioctl.c` for `OCFS2_IOC_MOVE_EXT`.
- Risks/study notes: header is minimal; all ABI and locking semantics are in `move_extents.c`.
