# Research: sources/bpf-next/include/net/genetlink.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/genetlink.h`
- Purpose: core Generic Netlink family/operation API exposed to kernel subsystems.
- Important symbols: `struct genl_family`, `genl_ops`, `genl_small_ops`, `genl_split_ops`, and `genl_info`; helpers cover message construction, parsing, multicast/unicast, notifications, and family registration.
- Dependencies/integration: layered over netlink core and net namespaces; supports family-level and per-op attribute policies plus per-socket private storage.
- Risks/study notes: family layout contains public and “private: internal use only” fields, so external users should initialize only documented members; `split_ops` requires exactly one of DO/DUMP capability paths, which is easy to misconfigure.
