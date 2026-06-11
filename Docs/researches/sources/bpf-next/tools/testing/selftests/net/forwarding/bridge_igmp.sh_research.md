# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_igmp.sh

Source group: `group-004641-4a7789fa2077`
Grouped report: `Docs/researches/groups/group-004641-4a7789fa2077_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_igmp.sh`
- Purpose: extensive bridge IGMP snooping regression suite covering IGMPv2 joins/leaves, IGMPv3 include/exclude state machine transitions, timer-driven behavior, automatic `S,G` creation, and per-VLAN snooping with STP changes.
- Important symbols/configuration: `TEST_GROUP`, multicast MAC constants, and a set of prebuilt IGMPv3 payload hex strings (`MZPKT_*`); helper flows `v3include_prepare()`, `v3exclude_prepare()`, `v3cleanup()`, and many `brmcast_*` assertions supplied by `lib.sh`.
- Dependencies: forwarding `lib.sh`; `bridge`; `jq`; `$MZ`; multicast-aware helper functions from the shared library.
- Integration role: drives raw IGMP packets into a bridge and validates MDB/source-list/filter-mode state plus forwarding decisions observed from host ports.
- Risks: timing-sensitive because membership intervals and query timers are part of the tested semantics. Readability depends on understanding the encoded `MZPKT_*` payloads. Several tests reprogram bridge multicast timers and versions in-place.
- Study notes: the script is effectively a userspace model-validation harness for bridge multicast state transitions; the precomputed packet payloads are the key artifact to decode if studying exact IGMPv3 record types.
