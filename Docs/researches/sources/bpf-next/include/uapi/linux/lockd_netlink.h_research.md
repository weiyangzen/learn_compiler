# Research: sources/bpf-next/include/uapi/linux/lockd_netlink.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/lockd_netlink.h`
- Purpose: auto-generated generic-netlink family definition for configuring/querying `lockd`.
- Important symbols: family metadata `LOCKD_FAMILY_NAME`, `LOCKD_FAMILY_VERSION`, server attrs `LOCKD_A_SERVER_*`, commands `LOCKD_CMD_SERVER_SET/GET`.
- Dependencies/configuration: generated from `Documentation/netlink/specs/lockd.yaml`; intended to match YNL/netlink tooling.
- Integration role: gives userspace a schema for lockd server grace time and port configuration/query operations.
- Risks: minimal header; actual attr types and policy live in the YAML/kernel implementation, so this alone is not enough for full client validation.
- Study notes: because it is generated, treat naming and numbering as mechanically derived ABI, not handwritten documentation.
