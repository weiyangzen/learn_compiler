# Research: sources/bpf-next/include/linux/net_tstamp.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/net_tstamp.h`
- Purpose: in-kernel helpers and extended data structures for hardware timestamping configuration.
- Important symbols: software/hardware flag masks, `struct hwtstamp_provider_desc`, `struct hwtstamp_provider`, `struct kernel_hwtstamp_config`, conversion helpers, `kernel_hwtstamp_config_changed()`.
- Dependencies/integration: wraps `uapi/linux/net_tstamp.h` and ethtool netlink generated enums; bridges legacy ioctl-visible `struct hwtstamp_config` to a richer kernel-only representation.
- Risks/study notes: `kernel_hwtstamp_config` carries extra routing metadata (`source`, `qualifier`, `ifr`, `copied_to_user`) not representable in UAPI, so lower drivers using only legacy structs can silently lose context.
