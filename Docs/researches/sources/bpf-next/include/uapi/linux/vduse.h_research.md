# Research: sources/bpf-next/include/uapi/linux/vduse.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/vduse.h`
Purpose: UAPI for VDUSE, the userspace-driven vDPA/virtio device framework.

- Important symbols: API version constants, control-device ioctls (`VDUSE_GET_API_VERSION`, `VDUSE_SET_API_VERSION`, `VDUSE_CREATE_DEV`, `VDUSE_DESTROY_DEV`), device ioctls for IOTLB, config, virtqueue setup/info/eventfds, UMEM registration, and control-message structs used with `read(2)`/`write(2)` on `/dev/vduse/$NAME`.
- Dependencies: `linux/types.h`; ioctl encoding macros are used but not included here directly.
- Integration role: splits responsibility between a global control device and per-device char devices. Userspace creates the device, registers memory/IOTLB mappings, configures virtqueues, services control requests, and injects interrupts.
- Risks: flexible-array structs (`vduse_dev_config`, `vduse_config_data`) require careful sizing. Several structures are version-gated by API version 1 (`ngroups`, `nas`, ASID-aware variants). Virtqueue state differs between split and packed rings, and request/response matching uses `request_id`.
- Study notes: this is both ioctl ABI and message ABI. The core concepts are virtqueue lifecycle, IOVA/IOTLB ownership, and userspace servicing of kernel-emitted device requests.
