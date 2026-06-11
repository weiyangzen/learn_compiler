# Research: sources/bpf-next/include/linux/sctp.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/sctp.h`
- Purpose: core SCTP protocol structure/constant header for in-kernel networking code, mapping RFC chunk/parameter/error layouts into C structs and enums.
- Important symbols/configuration: defines `struct sctphdr`, chunk headers, many chunk-specific structs (`sctp_data_chunk`, `sctp_init_chunk`, `sctp_sack_chunk`, `sctp_addip_chunk`, `sctp_auth_chunk`, etc.), enums for chunk IDs, parameter IDs, error causes, flags, and alignment helpers `SCTP_PAD4`/`SCTP_TRUNC4`. `sctp_hdr()` extracts the common header from an `sk_buff`.
- Dependencies/integration/risk/study notes: depends on IPv4/IPv6 address structs, skbuff transport headers, and UAPI SCTP definitions; it is the binary layout backbone for parse/build logic elsewhere in the SCTP stack. Risks are exact endianness (`__be16`, `__le32`, `__u32` mix), flexible-array parsing, and RFC extension overlap across AUTH, ADD-IP, PR-SCTP, RECONF, and UDP encapsulation. Study the common header/chunk model and parameter enums first; the rest is mostly wire-format specialization.
