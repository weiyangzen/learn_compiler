# Research: sources/bpf-next/include/rdma/ib_cache.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_cache.h`
Purpose: API for querying and holding cached RDMA port/GID/PKey/LMC state. Important symbols: `rdma_query_gid()`, `rdma_find_gid*()`, `rdma_read_gid_l2_fields()`, cached PKey/LMC/port-state getters, `rdma_get_gid_attr()`/`rdma_put_gid_attr()`/`rdma_hold_gid_attr()`, and `rdma_query_gid_table()`. Dependencies/integration: layered over `ib_verbs` objects and netdev-backed GID attributes, providing fast-path cached lookups for CM, SA, address resolution, and user verbs. Risks are reference-lifetime management for returned `ib_gid_attr` pointers and ambiguity between pure lookup helpers and ownership-taking helpers; study note: distinguish “find” APIs that likely return referenced attrs from raw cache reads.
