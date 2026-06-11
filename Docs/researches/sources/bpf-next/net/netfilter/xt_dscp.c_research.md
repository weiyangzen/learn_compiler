# Research: sources/bpf-next/net/netfilter/xt_dscp.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_dscp.c`
- Purpose: two related matches: `dscp` for DSCP field equality and `tos` revision 1 for masked TOS/traffic-class matching.
- Key symbols: `dscp_mt()` / `dscp_mt6()` extract DSCP by right-shifting `ipv4_get_dsfield()` / `ipv6_get_dsfield()`; `tos_mt()` applies mask/value matching for both families.
- Dependencies/integration: uses `xt_dscp_info` and `xt_tos_match_info`; registers four matches total.
- Risks/study notes: only `dscp` has an explicit range validator (`XT_DSCP_MAX`); `tos` trusts struct contents and masks directly.
