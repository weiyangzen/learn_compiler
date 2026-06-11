# Research: sources/bpf-next/include/linux/netfilter_bridge/ebtables.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter_bridge/ebtables.h`
- Purpose: ebtables bridge firewall framework declarations.
- Key symbols: `ebt_match`, `ebt_watcher`, `ebt_target`, `ebt_chainstack`, `ebt_table_info`, `ebt_table`, registration APIs, `ebt_do_table()`.
- Dependencies/integration: bridge analogue to x_tables but with separate hook signatures using `in/out` net devices and bridge hooks.
- Risks/study notes: base-chain detection is encoded by an extra bit in `hook_mask`; `ebt_invalid_target()` validates negative standard verdict space.
