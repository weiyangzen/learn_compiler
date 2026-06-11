# Research: sources/bpf-next/include/uapi/linux/dm-log-userspace.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dm-log-userspace.h`
- Defines the userspace dirty-log protocol for device-mapper: numeric request types `DM_ULOG_*`, protocol version `DM_ULOG_REQUEST_VERSION`, and `struct dm_ulog_request` with `luid`, `uuid[DM_UUID_LEN]`, sequencing, request type, error, and variable payload.
- Integration depends on `linux/dm-ioctl.h` for `DM_UUID_LEN` and on the documented netlink-connector transport; the main risk is strict request/payload coupling per opcode, plus forward-compatibility rules around `DM_ULOG_REQUEST_MASK` and request versioning.
