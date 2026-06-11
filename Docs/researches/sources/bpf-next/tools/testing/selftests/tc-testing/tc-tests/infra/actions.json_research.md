# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/infra/actions.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/infra/actions.json`
Purpose: infrastructure tests proving that filters can reference pre-created action objects by `index` instead of embedding full action specs. Important symbols are the referenced action families (`pedit`, `mpls`, `bpf`, `connmark`, `csum`, `ct`, `ctinfo`, `gact`, `gate`, `ife`, `mirred`, `nat`, `police`, `sample`, `skbedit`, `skbmod`, `tunnel_key`, `vlan`) plus one `-echo` stress case for very large filter commands. Dependencies: `nsPlugin`, ingress qdisc on `$DUMMY`, and successful prior `tc action add/actions add`; verification is intentionally shallow, usually only checking that the filter exists. Integration role: confirms filter/action object binding works across many action backends. Risks/study notes: because verification does not inspect action payloads, these are binding tests rather than semantic tests; the `ctinfo` case sets action object `index 1` but filter references `index 10`, which is worth reviewing as either alias behavior or a latent inconsistency.
