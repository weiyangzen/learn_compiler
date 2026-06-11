# Research: sources/bpf-next/include/rdma/ib_sa.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_sa.h`
Purpose: subnet administration client API plus SA record schemas, packing/unpacking hooks, and multicast/path/service query interfaces. Important symbols: SA method/attribute IDs, component-mask macros for path/multicast/service/guid records, core structs (`sa_path_rec`, `sa_service_rec`, `ib_sa_mcmember_rec`, `ib_sa_guidinfo_rec`, `ib_sa_client`, `ib_sa_multicast`), conversion helpers between IB/RoCE/OPA path encodings, and query/join/init/pack/unpack APIs. Dependencies/integration: depends on verbs, MAD, address, and OPA address headers; it is the schema/transport boundary used by CM, multicast membership, and route/path resolution. Risks are heavy protocol multiplexing inside `sa_path_rec` union, many component-mask contracts that callers must align with populated fields, and tricky OPA/IB conversion logic; study note: the inline conversion helpers are the highest-value read because they encode transport-family differences explicitly.
