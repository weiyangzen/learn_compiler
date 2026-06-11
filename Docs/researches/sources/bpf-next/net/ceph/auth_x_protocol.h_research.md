# Research: sources/bpf-next/net/ceph/auth_x_protocol.h

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/auth_x_protocol.h`
- Purpose: defines CephX wire protocol constants and packed request/reply structures shared by the CephX implementation.
- Important symbols and deps: opcodes like `CEPHX_GET_AUTH_SESSION_KEY`, key-usage constants for different encrypted blobs, and packed structs such as `ceph_x_ticket_blob`, `ceph_x_authenticate`, `ceph_x_authorize_a/b`, and `ceph_x_encrypt_header`.
- Integration, risks, study notes: this is ABI-critical wire-format source; structure packing, field order, and usage IDs must stay aligned with both crypto slots and encode/decode code in `auth_x.c`.
