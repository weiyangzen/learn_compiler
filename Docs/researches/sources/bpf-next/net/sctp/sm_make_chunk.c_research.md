# Research: sources/bpf-next/net/sctp/sm_make_chunk.c

Source group: `group-004137-f9fceb6e7af0`
Grouped report: `Docs/researches/groups/group-004137-f9fceb6e7af0_research.md`

## `sources/bpf-next/net/sctp/sm_make_chunk.c`
Purpose: this is the SCTP chunk construction and protocol-parameter processing layer. It builds outbound control/data chunks, serializes INIT/INIT-ACK/cookie/auth/reconfig/ADDIP payloads, reconstructs associations from cookies, validates inbound INIT/ASCONF/RE-CONFIG parameters, and mutates association state from parsed parameters.

Important symbols/configuration:
- Core allocators/builders: `_sctp_make_chunk()`, `sctp_make_control()`, `sctp_make_data()`, `sctp_addto_chunk()`, `sctp_addto_param()`, `sctp_chunkify()`.
- Handshake/control emitters: `sctp_make_init()`, `sctp_make_init_ack()`, `sctp_make_cookie_echo()`, `sctp_make_cookie_ack()`, `sctp_make_abort*()`, `sctp_make_op_error*()`, `sctp_make_auth()`.
- Reliability/congestion emitters: `sctp_make_sack()`, `sctp_make_shutdown*()`, `sctp_make_cwr()`, `sctp_make_ecne()`, `sctp_make_heartbeat*()`, `sctp_make_pad()`, `sctp_make_fwdtsn()`, `sctp_make_ifwdtsn()`.
- Address/reconfiguration emitters: `sctp_make_asconf*()`, `sctp_make_strreset_*()`, `sctp_make_reconf()`.
- Cookie path: `sctp_pack_cookie()` serializes `asoc->c`, peer INIT, and raw address list into a signed cookie; `sctp_unpack_cookie()` validates MAC, tag/port match, expiry, then recreates an association.
- Parameter validation/processing: `sctp_verify_init()`, `sctp_verify_param()`, `sctp_process_init()`, `sctp_process_param()`, `sctp_verify_asconf()`, `sctp_process_asconf()`, `sctp_verify_reconf()`.
- Feature gates are driven by endpoint/socket/network flags visible here: `ecn_enable`, `prsctp_enable`, `asconf_enable`, `reconf_enable`, `intl_enable`, `auth_enable`, `cookie_auth_enable`, `addip_noauth`, `cookie_preserve_enable`, IPv6-only socket checks.

Dependencies:
- Heavy coupling to SCTP core types and helpers from `<net/sctp/sctp.h>` and `<net/sctp/sm.h>`: associations, transports, address families, tsn maps, stream state, auth helpers, outqueue-facing chunk ownership.
- Linux skb/memory primitives: `alloc_skb`, `skb_put*`, `skb_tail_pointer`, `kmalloc/kzalloc/kmemdup`, refcount helpers.
- Crypto/auth support: `hmac_sha256`, `crypto_memneq`, shared-key reference management in control chunk destructor.
- Network byte-order conversions and address-family callbacks are pervasive and correctness-critical.

Integration role:
- This file is the serializer/deserializer boundary between SCTP state machine logic and wire-format chunks.
- State functions can request outbound packets by calling these constructors; side-effect processing later queues/transmits the returned `sctp_chunk`.
- Inbound INIT/COOKIE/ASCONF/RE-CONFIG handling depends on this file to turn raw TLVs into validated association capability/state updates.
- Cookie packing/unpacking is central to stateless handshake setup and collision recovery.

Risks:
- Length/padding correctness is delicate: `sctp_addto_chunk()` pads to 4-byte alignment, `sctp_addto_param()` does not. Callers must know which semantic they need.
- Several routines assume prevalidated structure lengths and types; misuse outside the normal verify-before-process path could corrupt parsing/state.
- Cookie reconstruction trusts serialized association fields after MAC/tag/port/expiry checks; any mismatch between packed layout and future structure evolution is high risk.
- Feature negotiation is interdependent: ADDIP without AUTH, AUTH random/HMAC/chunk parameter lengths, and supported extensions all have abort/error behavior that is easy to regress.
- Memory/error paths are numerous and sometimes partially side-effectful, especially around INIT/INIT-ACK, auth parameter duplication, and ASCONF response handling.

Study notes:
- Read in layers: chunk allocation primitives, handshake builders, cookie pack/unpack, INIT verify/process, then ASCONF/RE-CONFIG paths.
- Track where fields stay in network order versus host order; this file intentionally stores many INIT parameters in network order until later assignment.
- The repeated “reply to same transport/source” logic is a core SCTP multihoming rule implemented across many constructors.
- `sctp_make_sack()` and `sctp_chunk_assign_ssn/tsn()` are key for understanding reliability sequencing.
