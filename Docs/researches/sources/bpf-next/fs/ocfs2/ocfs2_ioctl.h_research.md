# Research: sources/bpf-next/fs/ocfs2/ocfs2_ioctl.h

Source group: `group-003645-6087a2514463`
Grouped report: `Docs/researches/groups/group-003645-6087a2514463_research.md`

## `sources/bpf-next/fs/ocfs2/ocfs2_ioctl.h`
Purpose: defines userspace ioctl ABI for space reservation, online resize, reflink, filesystem info queries, and extent moving/defrag.

Important symbols/configuration:
- Reservation ABI: `struct ocfs2_space_resv` and `OCFS2_IOC_{ALLOCSP,FREESP,RESVSP,...}`.
- Online resize ABI: `struct ocfs2_new_group_input`, `OCFS2_IOC_GROUP_EXTEND`, `OCFS2_IOC_GROUP_ADD{,64}`.
- Reflink ABI: `struct reflink_arguments`, `OCFS2_IOC_REFLINK`.
- Query ABI: `struct ocfs2_info`, `struct ocfs2_info_request`, typed payload structs, `enum ocfs2_info_type`, request flags `OCFS2_INFO_FL_*`, `OCFS2_IOC_INFO`.
- Defrag/move ABI: `struct ocfs2_move_extents`, `OCFS2_MOVE_EXT_FL_*`, `OCFS2_IOC_MOVE_EXT`.

Dependencies:
- Uses constants from `ocfs2_fs.h` such as UUID and label lengths.

Integration role:
- Public userspace/kernel boundary for OCFS2 management features.
- `ocfs2.h` includes this header, so ioctl definitions are part of core filesystem-visible API surface.

Risks:
- ABI stability matters: field sizes/order cannot change.
- Several pointer-like fields are `__u64` (`old_path`, `new_path`, request arrays), so compat handling and user copy logic elsewhere must be careful.
- Typo in comment `futhure` is harmless, but all reserved fields imply future extension pressure.

Study notes:
- These definitions do not show handlers, only wire format.
- The info-request design intentionally uses small extensible request structs for forward/backward compatibility.
