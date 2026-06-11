# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_acl_drops.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_acl_drops.sh`
- Purpose: validates ACL drop traps for ingress and egress `flow_action_drop`.
- Key symbols/config: each test installs a “pass” filter for observability plus a lower-priority drop rule, starts continuous traffic, then uses `devlink_trap_drop_test()` against either `ingress_flow_action_drop` or `egress_flow_action_drop`.
- Dependencies/integration: depends on bridge topology helpers, `tc` clsact on both switch ports, and devlink trap helpers from `devlink_lib.sh`.
- Risks/study notes: behavior hinges on filter ordering/handles (`101`, `102`) and continuous Mausezahn traffic. Cleanup is partly delegated to `devlink_trap_drop_cleanup()`.
