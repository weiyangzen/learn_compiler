# Research: sources/bpf-next/net/dsa/switch.h

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/switch.h`
- Purpose: shared notifier definitions for DSA tree-wide events.
- Important symbols: `DSA_NOTIFIER_*` enum and payload structs such as `dsa_notifier_bridge_info`, `dsa_notifier_fdb_info`, `dsa_notifier_vlan_info`, `dsa_notifier_tag_proto_info`, `dsa_notifier_conduit_state_info`.
- Dependencies/integration: consumed by `port.c`, `switch.c`, and other DSA internals.
- Risks/study notes: these structs are the internal event ABI of the DSA core; understanding them is key to following cross-chip propagation.
