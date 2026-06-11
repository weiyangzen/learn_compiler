# Research: sources/bpf-next/net/ceph/auth_none.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/auth_none.c`
- Purpose: implements the trivial “none” auth protocol, mainly carrying entity name and global id without cryptographic challenge/response.
- Important symbols and deps: backend ops are `reset`, `is_authenticated`, `should_authenticate`, `build_request`, `handle_reply`, and `ceph_auth_none_create_authorizer()`; per-client state is just `struct ceph_auth_none_info { bool starting; }`.
- Integration, risks, study notes: this backend mostly flips `starting` false after the first reply and emits a fixed authorizer blob; the small state surface makes it a good reference backend for understanding the `ceph_auth_client_ops` contract.
