# Research: sources/bpf-next/drivers/hwtracing/stm/policy.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/stm/policy.c`
- Configfs-based policy manager mapping logical identifiers to master/channel allocation ranges and binding one policy tree plus one framing protocol to each STM device.
- Important symbols: `struct stp_policy`, `struct stp_policy_node`; root subsystem `stp_policy_subsys`; lookup/bind helpers `stp_policy_node_lookup()`, `stp_policy_unbind()`, `get_policy_node_type()`.
- Dependencies/integration: consumed by `stm/core.c` for policy resolution during source/character-device assignment; optionally merges protocol-specific configfs attributes into policy-node types.
- Risks/study notes: only one policy may be bound per STM device at a time; node names encode `<device>[:<protocol>].<policy>` and parsing/binding failures are easy places to trace when configfs setup misbehaves.
