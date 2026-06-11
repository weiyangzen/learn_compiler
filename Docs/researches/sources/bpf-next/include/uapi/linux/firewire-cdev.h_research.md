# Research: sources/bpf-next/include/uapi/linux/firewire-cdev.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/firewire-cdev.h`
- Purpose: very large char-device UAPI for FireWire userspace stacks: events, request/response structs, isochronous I/O, PHY packets, bus reset handling, resource management, and ioctl ABI history.
- Important symbols: event type constants, `fw_cdev_event_*` structs and `union fw_cdev_event`, many `FW_CDEV_IOC_*` ioctls, ABI version history, and command structs such as `fw_cdev_send_request`, `allocate`, `create_iso_context`, `queue_iso`, `allocate_iso_resource`, `send_phy_packet`.
- Dependencies/integration/risk: depends on `<linux/firewire-constants.h>` plus ioctl/types; many events are variable-length and ABI-version dependent, with newer timestamped variants added in kernel 6.5. Study note: the embedded changelog is essential because backward compatibility is negotiated via `fw_cdev_get_info.version`.
