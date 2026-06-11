# Research: sources/bpf-next/include/uapi/linux/pfkeyv2.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/pfkeyv2.h`
Purpose: RFC 2367 PF_KEYv2 socket ABI for IPsec SADB messages and extensions. It defines packed message/extension structs (`sadb_msg`, `sadb_sa`, `sadb_lifetime`, `sadb_x_policy`, etc.), algorithm IDs, message types, SA states/types, and extension type numbers, depending only on `<linux/types.h>`. Risks/study: the file explicitly warns against arbitrary modification for standards compliance, uses packed structs plus network-order fields, and many payloads are variable-length tails that parsers must size from 64-bit-word units.
