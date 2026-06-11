# Research: sources/bpf-next/net/ceph/auth_x.h

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/auth_x.h`
- Purpose: declares CephX private types used by the backend.
- Important symbols and deps: `ceph_x_ticket_handler` stores per-service session key, ticket blob, and renewal metadata; `ceph_x_authorizer` stores the service authorizer buffer and encrypted scratch buffer `CEPHX_AU_ENC_BUF_LEN`; `ceph_x_info` holds the client secret, server challenge, key bitmap, and ticket rb-tree.
- Integration, risks, study notes: these layouts explain the ownership and cache model used in `auth_x.c`; the fixed encrypted buffer size is security-sensitive because it must accommodate multiple encrypted protocol variants.
