# Research: sources/bpf-next/drivers/infiniband/core/security.c

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/security.c`
Purpose: enforces InfiniBand pkey/security policy for QPs and MAD agents using Linux security hooks, and reacts to cache changes by forcing offending QPs into error.

- Important symbols: `ib_create_qp_security()`, `ib_open_shared_qp_security()`, `ib_close_shared_qp_security()`, `ib_destroy_qp_security_begin()/abort()/end()`, `ib_security_modify_qp()`, `ib_security_cache_change()`, `ib_security_release_port_pkey_list()`, `ib_mad_agent_security_setup()/cleanup()`, `ib_mad_agent_security_change()`, `ib_mad_enforce_security()`.
- Data model: each IB QP can have `ib_qp_security` with tracked main/alt `port+pkey` settings (`ib_ports_pkeys`), membership in per-port/per-pkey lists, shared-QP linkage, and destroy/error coordination state.
- Dependencies: LSM hooks `security_ib_alloc_security`, `security_ib_free_security`, `security_ib_pkey_access`, `security_ib_endport_manage_subnet`; cached pkey/subnet-prefix lookups; QP modify ops; MAD agent types.
- Integration role: inserted around QP modification and MAD agent setup to ensure userspace/kernel callers only use permitted pkeys and subnet-management operations.
- Risks: concurrency is subtle. Cache-change walkers do not hold the QP mutex until transitioning to error, so list insertion/removal ordering during modify/destroy is critical. Shared-QP security must mirror the real QP’s effective access.
- Study notes: the key pattern is “track every active pkey-index binding, then revalidate all affected QPs when the cached pkey/subnet data changes.”
