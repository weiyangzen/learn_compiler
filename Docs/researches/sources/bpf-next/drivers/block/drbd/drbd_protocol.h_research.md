# Research: sources/bpf-next/drivers/block/drbd/drbd_protocol.h

Source group: `group-001062-26d53c4e73bf`
Grouped report: `Docs/researches/groups/group-001062-26d53c4e73bf_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_protocol.h`
- Purpose: DRBD wire-protocol ABI definition. It enumerates packet IDs, feature flags, and packed on-the-wire structs exchanged between peers.
- Important symbols/configuration:
  - `enum drbd_packet` defines command IDs for data path, meta socket, resync/verify, connection-state changes, trim/write-same/zeroes, and handshake packets.
  - Header variants `p_header80`, `p_header95`, `p_header100` encode protocol-era differences, including volume-aware headers in newer versions.
  - Feature flags `DRBD_FF_TRIM`, `DRBD_FF_THIN_RESYNC`, `DRBD_FF_WSAME`, `DRBD_FF_WZEROES` gate capability negotiation and optional fields/behavior.
  - Core packet structs include `p_data`, `p_trim`, `p_wsame`, `p_block_ack`, `p_block_req`, `p_protocol`, `p_uuids`, `p_sizes`, `p_state`, and compressed bitmap encoding.
  - Comments explicitly mark values/layouts as protocol-sensitive and tie many fields to version-specific semantics.
- Dependencies/integration:
  - Consumed by sender/receiver code and by config/runtime logic such as `drbd_nl.c` queue-limit negotiation and feature checks.
  - Depends on shared DRBD constants like `UI_EXTENDED_SIZE`, `SHARED_SECRET_MAX`, `BM_BLOCK_SHIFT`, and `enum dds_flags`.
  - Bridges kernel block semantics (`REQ_OP_DISCARD`, write zeroes, write same) into DRBD peer protocol representation.
- Risks:
  - This is strict ABI: enum values, field ordering, packing, and byte-order assumptions must remain stable unless protocol versioning changes.
  - Some feature flags are overloaded (`DRBD_FF_WSAME` also implies larger max bio/discard behavior and extra `p_sizes` fields), which raises compatibility complexity.
  - Several structs have flexible array tails or version-dependent interpretation; sender/receiver must agree exactly on protocol/features.
- Study notes:
  - For behavior, pair this header with the send/receive implementation and with the version/feature checks in `drbd_nl.c`; this file defines the contract, not the policy.
