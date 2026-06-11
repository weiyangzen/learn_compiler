# Research: sources/bpf-next/net/bridge/netfilter/ebtable_filter.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebtable_filter.c`
Purpose: registers the legacy ebtables `filter` table with `INPUT`, `FORWARD`, and `OUTPUT` base chains.

Important symbols/configuration: `FILTER_VALID_HOOKS` maps to `NF_BR_LOCAL_IN`, `NF_BR_FORWARD`, and `NF_BR_LOCAL_OUT`; `ebt_ops_filter[]` installs `ebt_do_table` at bridge filter priorities.

Dependencies and integration: uses the legacy core table-template model (`ebt_register_template`, per-net table instantiation, `ebt_register_table`).

Risks: this is mostly glue, but hook priorities define real packet ordering relative to other bridge netfilter consumers.

Study notes: a good minimal example of how legacy table modules are structured around templates plus per-net registration.
