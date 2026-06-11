# Research: sources/bpf-next/include/uapi/linux/seg6_hmac.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/seg6_hmac.h`
- Purpose: SRv6 HMAC TLV layout and algorithm IDs.
- Important symbols/config: `SEG6_HMAC_SECRET_LEN`, `SEG6_HMAC_FIELD_LEN`, `struct sr6_tlv_hmac`, and `SEG6_HMAC_ALGO_*`.
- Dependencies/integration: builds on `seg6.h` TLV header and is used with SRH HMAC TLVs and generic-netlink HMAC key config.
- Risks: mixed endianness (`__be32 hmackeyid`) and packed TLV interpretation matter for interoperable wire encoding.
- Study notes: the TLV payload is fixed-size once the TLV header is present.
