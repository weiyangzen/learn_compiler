# Research: sources/bpf-next/fs/ocfs2/ocfs1_fs_compat.h

Source group: `group-003645-6087a2514463`
Grouped report: `Docs/researches/groups/group-003645-6087a2514463_research.md`

## `sources/bpf-next/fs/ocfs2/ocfs1_fs_compat.h`
Purpose: defines legacy OCFS1 on-disk sector-0/sector-1 headers that OCFS2 writes as valid-but-unmountable compatibility markers.

Important symbols/configuration:
- Signature/version constants: `OCFS1_VOLUME_SIGNATURE`, `OCFS1_MAJOR_VERSION`, `OCFS1_MINOR_VERSION`.
- Disk structs: `struct ocfs1_vol_disk_hdr`, `struct ocfs1_disk_lock`, `struct ocfs1_vol_label`.

Dependencies:
- Only standard fixed-width kernel integer types.

Integration role:
- ABI/on-disk compatibility definition for the first two sectors of an OCFS2 volume.
- Lets older OCFS1 tooling detect the volume and fail cleanly rather than misinterpreting later OCFS2 metadata.

Risks:
- Structure layout is effectively disk ABI; field order, sizes, and alignment comments matter.
- Any accidental padding/layout drift would break compatibility assumptions.

Study notes:
- This is not active runtime logic here; it is a format contract.
- The comments with offsets are useful for verifying exact binary layout.
