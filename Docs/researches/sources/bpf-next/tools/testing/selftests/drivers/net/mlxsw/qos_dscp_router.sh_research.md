# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_dscp_router.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_dscp_router.sh`
- Purpose: tests routed DSCP behavior with and without `net.ipv4.ip_forward_update_priority`, plus interactions with pedit and map removal.
- Key symbols/config: `reprioritize()` models kernel `rt_tos2priority`; `dscp_ping_test()` tracks request and reply DSCP transformations through the router. `test_pedit_norewrite()` proves explicit DSCP modification suppresses normal rewrite; `test_dscp_leftover()` checks cleanup when the last APP rule is removed.
- Dependencies/integration: uses routed topology, `dcb app dscp-prio`, tc capture helpers, and sysctl toggling.
- Risks/study notes: this file is a good behavioral reference for the routed DSCP pipeline. It assumes a direct DSCP<->priority mapping on both switch ports.
