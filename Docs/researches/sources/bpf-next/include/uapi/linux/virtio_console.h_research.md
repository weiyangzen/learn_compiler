# Research: sources/bpf-next/include/uapi/linux/virtio_console.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_console.h`
- Purpose: virtio console/multiport configuration and control-message ABI.
- Important symbols: feature bits `VIRTIO_CONSOLE_F_SIZE`, `...MULTIPORT`, `...EMERG_WRITE`; packed config `virtio_console_config`; control message `virtio_console_control`; control event IDs like `PORT_ADD`, `PORT_READY`, `RESIZE`, `PORT_NAME`.
- Dependencies/integration: depends on standard virtio headers; used over control/data virtqueues rather than ioctls.
- Risks/study notes: port IDs use `VIRTIO_CONSOLE_BAD_ID` as sentinel; config/event handling is feature-dependent, especially multiport and emergency-write support.
