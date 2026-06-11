# Research: sources/bpf-next/net/ceph/decode.c

Source group: `group-004044-f94745c09129`
Grouped report: `Docs/researches/groups/group-004044-f94745c09129_research.md`

## `sources/bpf-next/net/ceph/decode.c`
- Purpose: encode/decode Ceph network address structures, including legacy single-address and versioned/address-vector forms used by msgr1/msgr2.
- Important symbols: `ceph_decode_entity_addr()`, `ceph_decode_entity_addrvec()`, `ceph_entity_addr_encoding_len()`, `ceph_encode_entity_addr()`, plus internal `ceph_decode_entity_addr_versioned()` and `_legacy()`.
- Configuration/dependencies: built on `ceph_start_decoding`, `ceph_decode_*_safe`, endian helpers, and `ceph_pr_addr()` for diagnostics; understands Ceph address type markers `0`, `1`, and addrvec marker `2`.
- Integration role: this is the shared serialization boundary between monitor parsing, messenger handshakes, and peer address advertisement. `ceph_decode_entity_addrvec()` selects exactly one address of desired type (`MSGR2` or `LEGACY`) from an encoded vector.
- Risks: decoding is intentionally strict; duplicate matches, unknown markers, oversize sockaddr payloads, or missing target types become hard errors. The “no match but addr_cnt==0 / all-zero single entry” cases are special compatibility paths.
- Study notes: the code normalizes sockaddr family endianness on decode and recomputes encoded sockaddr length from family on encode, so wire-size decisions are family-sensitive rather than fixed-size struct copies.
