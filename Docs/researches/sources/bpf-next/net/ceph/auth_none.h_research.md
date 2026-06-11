# Research: sources/bpf-next/net/ceph/auth_none.h

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/auth_none.h`
- Purpose: declares the null-auth private structures and initializer.
- Important symbols and deps: `struct ceph_none_authorizer` embeds `struct ceph_authorizer` plus a fixed `buf[128]`; `struct ceph_auth_none_info` carries the `starting` flag; exports `ceph_auth_none_init()`.
- Integration, risks, study notes: the fixed authorizer buffer size is part of the backend’s visible wire-build constraint; changes here affect both backend allocation and auth framework expectations.
