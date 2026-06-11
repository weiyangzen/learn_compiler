# Research: sources/bpf-next/include/uapi/linux/ipv6.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ipv6.h`
Purpose: IPv6 base UAPI for packet headers, advanced socket ancillary structs, routing headers, and per-device config indices. Important symbols: `IPV6_MIN_MTU`, `in6_pktinfo`, `ip6_mtuinfo`, `ipv6_rt_hdr`, `ipv6_opt_hdr`, `rt0_hdr`, `rt2_hdr`, `ipv6hdr`, and `DEVCONF_*` enum. Dependencies/integration: uses `<linux/in6.h>`, libc-compat guards, endian bitfields, and `__struct_group`; shared across kernel networking, libc headers, raw packet tools, and BPF. Risks/study notes: comments explicitly warn `ipv6hdr`’s class/flow representation is historical/awkward; bitfield/endian assumptions and deprecated SRCRT types matter for ABI consumers.
