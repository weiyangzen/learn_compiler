# Research: sources/bpf-next/include/uapi/linux/if_arp.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_arp.h`
Purpose: ARP protocol and ARP-related ioctl definitions.
Important symbols: hardware type constants `ARPHRD_*`, opcode constants `ARPOP_*`, ioctl structs `arpreq`/`arpreq_old`, ARP entry flags `ATF_*`, and `struct arphdr`.
Dependencies/integration: Includes `<linux/netdevice.h>`; central to socket/ioctl interfaces and link-layer type identification across networking code.
Risks/study notes: `ARPHRD_*` is a large shared namespace used far beyond ARP itself. `arpreq_old` exists for compatibility, so ioctl handlers and tooling may need to support both layouts.
