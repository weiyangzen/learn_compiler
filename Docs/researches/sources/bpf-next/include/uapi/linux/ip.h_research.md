# Research: sources/bpf-next/include/uapi/linux/ip.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ip.h`
Purpose: IPv4 protocol header and constants UAPI for socket/network consumers. Important symbols: TOS/precedence macros, IP option codes (`IPOPT_*`), `struct iphdr`, ESP/AH/IPComp/BEET/IPTFS helper headers, and the `IPV4_DEVCONF_*` enum indexing IPv4 device sysctl/config slots. Dependencies/integration: uses `<asm/byteorder.h>` bitfield endianness and `__struct_group`; shared by networking stack, packet parsers, BPF, and userspace tools that inspect raw IPv4 packets. Risks/study notes: `iphdr` bitfields are endian-sensitive; comments note historical/legacy semantics and option parsing is tightly size-bound (`MAX_IPOPTLEN`), so verify layout assumptions against compiler/arch rules.
