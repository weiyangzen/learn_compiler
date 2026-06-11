# Research: sources/bpf-next/include/uapi/linux/if_arcnet.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_arcnet.h`
Purpose: ARCnet frame/header definitions and protocol IDs.
Important symbols: ARC protocol IDs (`ARC_P_*`), address/header sizes, RFC1201/RFC1051/ether-encap structs, low-level `arc_hardware`, and full frame header `struct archdr`.
Dependencies/integration: Includes `<linux/if_ether.h>` for embedded Ethernet header use in encapsulation mode.
Risks/study notes: Flexible-array payloads and multiple encapsulation unions mean decoders must choose layout by protocol ID. Comments note that “cookie” fields in `arc_cap` are not actually transmitted.
