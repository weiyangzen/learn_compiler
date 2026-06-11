# Research: sources/bpf-next/block/opal_proto.h

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/opal_proto.h`
- Purpose: defines on-wire constants, enums, bit masks, and packed structs for TCG Opal / self-encrypting drive protocol handling.
- Important symbols: token enums (`enum opal_response_token`, `enum opal_token`), UID/method enums (`enum opal_uid`, `enum opal_method`), feature codes (`FC_*`), packet/header structs (`opal_compacket`, `opal_packet`, `opal_data_subpacket`, `opal_header`), discovery feature descriptors (`d0_*`).
- ABI/binary relevance: all protocol structs are layout-sensitive and use big-endian integer types; discovery and packet parsing code elsewhere will rely on exact field widths and packing.
- Dependencies: only `<linux/types.h>` here, but intended consumers are block security/Opal transport code.
- Integration role: shared protocol description layer for discovery, session management, locking-range operations, and feature parsing.
- Risks/study notes: many constants come directly from TCG specs and must remain stable; variable-length payloads like `struct d0_features` require careful bounds checking by callers; mixed bitfield/byte-array encodings reflect spec layout, not C convenience.
