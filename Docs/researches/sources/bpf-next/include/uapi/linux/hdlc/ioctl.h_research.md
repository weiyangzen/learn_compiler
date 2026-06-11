# Research: sources/bpf-next/include/uapi/linux/hdlc/ioctl.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hdlc/ioctl.h`
Purpose: Serial/HDLC protocol configuration types and constants for `if_settings`/ioctl-based network interface configuration.
Important symbols: clock/encoding/parity/LMI enums, and structs `sync_serial_settings`, `te1_settings`, `raw_hdlc_proto`, `fr_proto`, `fr_proto_pvc`, `fr_proto_pvc_info`, `cisco_proto`, `x25_hdlc_proto`.
Dependencies/integration: Pulled into `linux/if.h`; userspace passes these through `struct if_settings` for serial WAN and HDLC link configuration.
Risks/study notes: `IFNAMSIZ` is used without a local include, so this relies on inclusion context. Layout is plain C typedef structs, so cross-compiler ABI is simpler than bitfield-heavy UAPIs.
