# Research: sources/bpf-next/net/batman-adv/bat_algo.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/batman-adv/bat_algo.c`
- Purpose: algorithm registry/selection layer for batman-adv routing backends.
- Important symbols: global `batadv_routing_algo` default `"BATMAN_IV"`; `batadv_algo_list`; `batadv_algo_register()`, `batadv_algo_get()`, `batadv_algo_select()`; netlink dumper `batadv_algo_dump()`; module param validator `batadv_param_set_ra()`.
- Dependencies: relies on `struct batadv_algo_ops` from `main.h`, generic netlink family definitions, and registered algorithm implementations from other files.
- Integration role: decouples mesh core from specific routing metrics/protocol generations (IV vs V).
- Risks: registry is an unprotected hlist after init/registration assumptions; registration rejects partially implemented ops but only checks a subset.
- Study notes: this is the entry point for understanding how BATMAN_IV and BATMAN_V plug into the same mesh core.
