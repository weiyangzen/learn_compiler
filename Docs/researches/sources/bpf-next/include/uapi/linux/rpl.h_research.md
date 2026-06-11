# Research: sources/bpf-next/include/uapi/linux/rpl.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/rpl.h`
- Purpose: UAPI for IPv6 RPL Source Routing header layout.
- Important symbols/config: `struct ipv6_rpl_sr_hdr` with endian-dependent packed bitfields for `cmpri/cmpre/pad`, plus flexible array union for segment data.
- Dependencies/integration: depends on `asm/byteorder.h`, `linux/in6.h`; intended for constructing/parsing RPL SRH payloads.
- Risks: packed bitfields are endianness-sensitive and easy to misuse; callers must choose `rpl_segaddr` vs `rpl_segdata` interpretation based on header compression rules.
- Study notes: unlike SRv6 `seg6.h`, this is RPL-specific compressed-routing format.
