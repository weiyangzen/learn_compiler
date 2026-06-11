# Research: sources/bpf-next/drivers/staging/vme_user/vme_user.c

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/staging/vme_user/vme_user.c`
- User-space access driver that exposes one selected VME bridge as `/dev/bus/vme/*` character devices, preserving a legacy-style interface for 4 master windows, 4 slave windows, and one control node.
- Important symbols/config: `struct image_desc` tracks per-node buffers/resources/mmap refs; `vme_user_fops` wires read/write/llseek/ioctl/mmap; `VME_MAJOR` is fixed at 221; slave windows get coherent buffers via `vme_alloc_consistent()`, masters use kernel bounce buffers; `VME_IRQ_GEN`, `VME_GET/SET_MASTER`, and `VME_GET/SET_SLAVE` are the supported ioctls.
- Dependencies/integration: depends on the generic VME API from `vme.h` and ABI structs from `vme_user.h`; registers as a `vme_driver` and binds through `vme_bus_type`. Risks/study notes: the driver is intentionally single-device (`vme_user_bridge` global) and `VME_USER_BUS_MAX` is 1; `vme_user_match()` compares `vme_slot_num(vdev)` against `vdev->num`, which looks like slot-vs-enumeration conflation; mmap reference counting is local to masters and blocks reconfiguration, so any crashy path around `mmap_count` deserves attention.
