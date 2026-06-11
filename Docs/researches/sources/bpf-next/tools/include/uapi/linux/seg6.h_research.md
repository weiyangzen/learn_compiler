# Research: sources/bpf-next/tools/include/uapi/linux/seg6.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/seg6.h`
- Purpose: UAPI for SRv6 Segment Routing Header wire-format helpers.
- Important symbols: `struct ipv6_sr_hdr`, SRH flag bits `SR6_FLAG1_*`, TLV type IDs `SR6_TLV_*`, `sr_has_hmac`, `struct sr6_tlv`.
- Dependencies: `<linux/types.h>`, `<linux/in6.h>` for `struct in6_addr`.
- Integration role: shared format definitions for route encapsulation/control-plane tools handling SRH construction or parsing.
- Risks: flexible arrays mean caller computes actual header length; `first_segment` comment notes semantic alias to SRH `last_entry`, which can confuse readers.
- Study notes: small, wire-format-focused header; local processing behaviors are in `seg6_local.h`.
