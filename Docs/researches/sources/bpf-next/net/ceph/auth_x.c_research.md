# Research: sources/bpf-next/net/ceph/auth_x.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/auth_x.c`
- Purpose: implements CephX authentication/authorization, including ticket acquisition and renewal, authorizer construction, encrypted challenge/reply exchange, service-ticket caching, and message signing.
- Important symbols and deps: central state is `struct ceph_x_info` with secret key, rb-tree of `ceph_x_ticket_handler`, and cached auth authorizer; key flows are `ceph_x_build_request()`, `ceph_x_handle_reply()`, `process_one_ticket()`, `ceph_x_build_authorizer()`, `ceph_x_verify_authorizer_reply()`, and `ceph_x_sign_message()`. It depends on `crypto.c`, `auth_x_protocol.h`, Ceph buffer management, and messenger feature bits.
- Integration, risks, study notes: this file is wire-format and lifetime heavy: ticket validity uses `renew_after`/`expires`, secrets are decrypted into mutable buffers and sometimes zeroed, and usage-slot indexing must match prepared crypto transforms. Study in stages: ticket cache model, auth monitor handshake, service authorizer handshake, then message-signature logic.
