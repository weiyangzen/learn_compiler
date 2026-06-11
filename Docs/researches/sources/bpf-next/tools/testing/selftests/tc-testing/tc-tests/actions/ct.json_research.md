# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/ct.json

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/ct.json`
Purpose: broad test matrix for `ct` action syntax, attributes, filter attachment contexts, and one packet-path scenario. Important symbols/config: covers `zone`, `commit`, `mark`, `label`, NAT IPv4/IPv6/range syntax, `force`, cookies, `no_percpu`, ingress/egress/shared-block attachment, and a Scapy-driven DNAT tuple-conflict scenario. Dependencies/integration: uses `nsPlugin`, sometimes `scapyPlugin`, regex or JSON verification, and both `action` and `filter` tc subcommands. Risks/study notes: duplicate `"plugins"` key in one JSON object means earlier value is shadowed by the later one; this file spans both parser tests and real datapath interactions, so failures can come from multiple layers.
