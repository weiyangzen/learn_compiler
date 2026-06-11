# Research: sources/bpf-next/net/batman-adv/bat_algo.h

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/batman-adv/bat_algo.h`
- Purpose: declarations for the batman-adv routing algorithm registry.
- Important symbols: `batadv_routing_algo[]`, registry/select/dump APIs.
- Dependencies: includes `main.h` for core types and netlink types for dump callback.
- Integration role: shared contract between mesh core and algorithm implementations.
- Risks: none locally; semantics are implemented in `bat_algo.c`.
- Study notes: pairs with `bat_algo.c`; helpful for locating pluggable algorithm touchpoints.
