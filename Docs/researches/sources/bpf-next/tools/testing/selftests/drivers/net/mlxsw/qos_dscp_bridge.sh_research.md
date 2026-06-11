# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_dscp_bridge.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_dscp_bridge.sh`
- Purpose: tests DSCP-based priority mapping and DSCP rewrite across a pure L2 bridge.
- Key symbols/config: `switch_create()` installs two distinct `dcb dscp-prio` maps on ingress/egress ports. `dscp_ping_test()` computes expected ingress/egress DSCP values from a priority index and verifies both request and reply captures using `dscp_capture_install()` helpers on hosts.
- Dependencies/integration: depends on tc clsact capture helpers from `lib.sh`, Mausezahn/ping tooling, and bridge setup.
- Risks/study notes: useful as a compact end-to-end example of DSCP rewrite symmetry. The counters are exact-match based, so unrelated traffic would pollute the assertion.
