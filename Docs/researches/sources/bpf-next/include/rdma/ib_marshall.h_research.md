# Research: sources/bpf-next/include/rdma/ib_marshall.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_marshall.h`
Purpose: small marshalling shim for copying kernel RDMA attributes into user-visible ABI structs. Important symbols: `ib_copy_qp_attr_to_user()`, `ib_copy_ah_attr_to_user()`, `ib_copy_path_rec_to_user()`. Dependencies/integration: bridges `ib_verbs` / `ib_sa` kernel structs to `ib_user_verbs.h` / `ib_user_sa.h` layouts, so it is a narrow ABI adapter layer. Risks are silent ABI drift if kernel structs evolve without corresponding copy logic; study note: useful as the handoff point when tracing what user space can actually observe from internal verbs/path objects.
