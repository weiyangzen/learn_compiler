# Research: sources/bpf-next/include/uapi/linux/if.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if.h`
Purpose: Core networking interface UAPI: interface names, flags, HDLC-related settings hooks, `ifreq`, `ifconf`, and operational/link-mode enums.
Important symbols: `IFNAMSIZ`, `enum net_device_flags`, interface/protocol type constants (`IF_IFACE_*`, `IF_PROTO_*`), `struct ifmap`, `struct if_settings`, `struct ifreq`, `struct ifconf`, and many `ifr_*` accessor macros.
Dependencies/integration: Includes libc-compat/socket/compiler headers and also `linux/hdlc/ioctl.h`, making it a central dependency for many networking ioctls.
Risks/study notes: This is classic ioctl ABI territory where union overlay and libc compatibility macros matter heavily. Many flags are marked volatile or sysfs-togglable, which is useful for interpreting whether userspace writes are expected to persist.
