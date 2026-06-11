# Research: sources/bpf-next/drivers/virt/vboxguest/vboxguest_core.h

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virt/vboxguest/vboxguest_core.h`
- Purpose: shared internal definitions for the vboxguest driver core, including device/session state and private helper prototypes.
- Important symbols: `struct vbg_dev`, `struct vbg_session`, `struct vbg_mem_balloon`, `struct vbg_bit_usage_tracker`; compatibility ioctl defines `VBG_IOCTL_VMMDEV_REQUEST_BIG_ALT` and `VBG_IOCTL_LOG_ALT`.
- Dependencies: includes Linux driver/input/misc/wait/workqueue headers plus exported UAPI/protocol headers `linux/vboxguest.h` and local `vmmdev.h`.
- Integration role: defines the lock/state layout that coordinates PCI probe code, ioctl/session code, HGCM utilities, ISR, and mouse/input support.
- Risks: comments document lock ownership, but no type-level enforcement exists; `vbg_session.cancel_waiters` is protected by `event_spinlock`, while other session fields are under `session_mutex`, so readers need to track lock domains carefully.
- Study notes: header exposes only a narrow API outward (`vbg_core_*`, ISR, mouse callback) and keeps request/HGCM helpers as private cross-file interfaces.
