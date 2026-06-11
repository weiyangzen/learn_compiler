# Research: sources/bpf-next/net/ceph/auth.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/auth.c`
- Purpose: generic Ceph auth framework that negotiates auth protocol, dispatches protocol-specific ops, builds monitor/service auth messages, and manages authorizers for msgr1/msgr2 flows.
- Important symbols and deps: protocol selection via `supported_protocols[]`, `init_protocol()`, and `ceph_auth_client_ops`; key entry points are `ceph_auth_init()`, `ceph_handle_auth_reply()`, `ceph_build_auth()`, `__ceph_auth_get_authorizer()`, and the msgr2 helpers `ceph_auth_get_request()`/`ceph_auth_handle_*`. Depends on `auth_none` and `auth_x` backends plus Ceph encode/decode helpers.
- Integration, risks, study notes: all mutable auth-client state is serialized by `ac->mutex`; protocol switches destroy prior backend state, and many paths assume backend ops are present and correct. Study this file as the backend-neutral control plane, then map its callbacks to `auth_none.c` and `auth_x.c`.
