# Research: sources/bpf-next/fs/freevxfs/vxfs_fshead.h

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_fshead.h`
- Purpose: defines the on-disk VxFS fileset header record used during mount bootstrap.
- Important symbols: `struct vxfs_fsh` and its key fields `fsh_iauino`, `fsh_ilistino[]`, `fsh_lctino`, `fsh_maxinode`.
- Dependencies/integration: parsed by `vxfs_fshead.c`.
- Risks: comments explicitly note that only an initial subset is modeled because later fields vary by VxFS version/port.
- Study notes: the header is intentionally partial; consumers should not assume the C struct covers the entire on-disk record.
