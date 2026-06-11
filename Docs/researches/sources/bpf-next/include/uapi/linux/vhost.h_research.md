# Research: sources/bpf-next/include/uapi/linux/vhost.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/vhost.h`
- Purpose: ioctl ABI for userspace hypervisors configuring in-kernel vhost accelerators and vhost-vDPA devices.
- Important symbols: ownership/setup ioctls (`VHOST_SET_OWNER`, `VHOST_RESET_OWNER`, `VHOST_SET_MEM_TABLE`), vring setup/eventfd ioctls, worker-management ioctls (`VHOST_NEW_WORKER`, `VHOST_ATTACH_VRING_WORKER`), backend feature ioctls, and device-family extensions for net, scsi, vsock, and vDPA.
- Dependencies/integration: depends on `vhost_types.h` for almost every ioctl argument struct, plus `linux/ioctl.h`/`linux/types.h`; `VHOST_VIRTIO` is the shared ioctl class.
- Risks/study notes: ioctl numbers are stable ABI and shared across device types, so correct struct selection is critical; some commands are configuration-conditional or legacy-sensitive, and ownership ordering matters because many commands are only valid after `VHOST_SET_OWNER`.
