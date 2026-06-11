# Research: sources/bpf-next/include/linux/icmp.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/icmp.h`
- Purpose: internal ICMPv4 helper/header layer on top of UAPI ICMP definitions.
- Important symbols/config: `icmp_hdr()`, `icmp_is_err()`, RFC 4884 helpers/constants, interface-information object definitions, and `struct icmp_ext_iio_name_subobj`.
- Dependencies: `sk_buff` transport-header access, UAPI `icmp.h`, and extended error queue types.
- Integration role: networking code uses this for cheap header access, error-type classification, and parsing/constructing ICMP extensions.
- Risks: `icmp_hdr()` trusts transport-header placement; callers must ensure `skb` parsing state is valid. `icmp_is_err()` is a strict switch and only covers classic error message types.
- Study notes: RFC 4884/5837 support here is additive metadata handling, not full protocol logic; pair this with the ICMP send/error paths in IPv4 code.
