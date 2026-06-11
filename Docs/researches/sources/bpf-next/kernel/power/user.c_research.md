# Research: sources/bpf-next/kernel/power/user.c

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/user.c`
- Purpose: `/dev/snapshot` userspace control/data plane for software suspend/resume, exposing ioctls and read/write streaming around the snapshot engine.
- Important symbols: `snapshot_state`, `snapshot_open()`, `snapshot_release()`, `snapshot_read()`, `snapshot_write()`, `snapshot_ioctl()`, `snapshot_set_swap_area()`, `is_hibernate_resume_dev()`.
- Interfaces: misc device `snapshot`; ioctls include freeze/unfreeze, create image, atomic restore, free image, get/set image sizing, swap-page allocation/free, S2RAM, platform support toggle, power-off, and resume swap area selection; compat ioctl support is present.
- Dependencies: `hibernate.c` orchestration helpers, `snapshot.c` streaming/finalization, swap allocator helpers, suspend entry points, PM notifiers, process freezing, and device hotplug/system-transition locks.
- Integration role: privileged userspace alternative to the simple sysfs flow, enabling custom image handling and staged resume logic.
- Risks and study notes: statefulness is centralized in one global `snapshot_state`, so only one session is expected; many ioctls require precise mode/frozen/ready sequencing; resume mode may wait for device probing before writes/ioctls (`need_wait`), which affects userspace timing assumptions.
