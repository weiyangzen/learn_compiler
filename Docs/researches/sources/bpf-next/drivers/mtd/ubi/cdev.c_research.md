# Research: sources/bpf-next/drivers/mtd/ubi/cdev.c

Source group: `group-002349-47b1f071bb1a`
Grouped report: `Docs/researches/groups/group-002349-47b1f071bb1a_research.md`

## `sources/bpf-next/drivers/mtd/ubi/cdev.c`
Implements the UBI userspace character-device ABI: whole-device ioctls, per-volume open/read/write/ioctl behavior, and the control device used to attach/detach MTDs.

Important symbols/config:
- Open-mode helpers: `get_exclusive()`, `revoke_exclusive()`.
- Volume file ops: `vol_cdev_open`, `vol_cdev_release`, `vol_cdev_read`, `vol_cdev_write`, `vol_cdev_ioctl`.
- Device/control ioctls: `ubi_cdev_ioctl`, `ctrl_cdev_ioctl`.
- Validators/helpers: `verify_mkvol_req()`, `verify_rsvol_req()`, `rename_volumes()`, `ubi_get_ec_info()`.

Dependencies/integration:
- Depends on the ABI in `<mtd/ubi-user.h>`.
- Uses core UBI operations from other subsystems: volume open/close, EBA read/write/unmap, resize/create/remove/rename, scrub checks, ubiblock creation/removal.
- `build.c` exposes these `file_operations` through per-device cdevs and the `ubi_ctrl` miscdevice.

Risks:
- Update and atomic-LEB-change state is persistent across writes; `vol_cdev_release()` explicitly marks interrupted updates as damage/cancel, so partial userspace sessions matter.
- Direct writes bypass the update path and require strict alignment; they are limited to dynamic volumes and enabled by `UBI_VOL_PROP_DIRECT_WRITE`.
- Most management ioctls are gated by `CAP_SYS_RESOURCE`; callers without privilege fail early.
- `rename_volumes()` is complex: it pre-opens volumes, detects duplicate ids/names, and may remove conflicting targets; busy volumes can abort the batch.

Study notes:
- The read/write path is thin glue over EBA plus volume state flags (`updating`, `changing_leb`, `direct_writes`).
- The split between `ubi_cdev_ioctl` and `ctrl_cdev_ioctl` mirrors the three UBI device types mentioned in the file header: volume cdev, UBI cdev, control cdev.
