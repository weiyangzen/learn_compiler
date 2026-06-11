# Research: sources/bpf-next/include/uapi/linux/seg6.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/seg6.h`
- Purpose: base SRv6 Segment Routing Header definition and TLV constants.
- Important symbols/config: `struct ipv6_sr_hdr`, flag bits `SR6_FLAG1_*`, TLV type IDs `SR6_TLV_*`, `sr_has_hmac()` helper, and `struct sr6_tlv`.
- Dependencies/integration: included by SEG6 tunnel/local/HMAC headers and by userspace netlink configuration tools.
- Risks: `segments[]` is a flexible array and `hdrlen` is in 8-byte units; parsers must calculate total length correctly.
- Study notes: this is the common SRH wire-format anchor for the rest of the SEG6 headers.
