# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_ipip.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_ipip.sh`
- Purpose: tests `decap_error` tunnel exception handling for GRE/IPIP-over-IPv4.
- Key symbols/config: `ipip_payload_get()` builds raw GRE + inner IPv4 bytes; `ecn_decap_test()` validates ECN decap errors; `no_matching_tunnel_test()` covers source-IP and GRE-key mismatches. The test recreates the GRE tunnel midway to switch between keyed and unkeyed expectations.
- Dependencies/integration: uses routed underlay plus tunnel helpers (`tunnel_create`, `tunnel_destroy`) and devlink trap exception helpers.
- Risks/study notes: correctness depends on exact raw header encoding and the absence of any matching decapped egress packet on `$swp1`.
