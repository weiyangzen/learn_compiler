# Research: sources/bpf-next/drivers/net/ethernet/sfc/tc.c

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tc.c`
Implements a large TC flower offload control plane for EF100/MAE hardware. Major responsibilities are match parsing (`efx_tc_flower_parse_match()`), device-to-mport mapping, deduplicated MAC-pedit and encap-match management, recirculation ID allocation, LHS/RHS conntrack rule handling, action-set/action-set-list construction, default/fallback rule programming, and stats/destroy flows. Dependencies include MAE firmware APIs, representor support, conntrack/counter/encap helper modules, rhashtable/IDA, and Linux flow dissector and indirect-block APIs. The main risks are feature-combination complexity and lifecycle coupling: action ordering is tightly constrained, foreign tunnel rules use pseudo/direct encap-match bookkeeping, many unsupported cases are rejected mid-parse, and teardown only does best-effort cleanup if rule removal did not happen earlier.
