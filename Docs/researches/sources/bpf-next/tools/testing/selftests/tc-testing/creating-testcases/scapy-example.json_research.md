# Research: sources/bpf-next/tools/testing/selftests/tc-testing/creating-testcases/scapy-example.json

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/creating-testcases/scapy-example.json`
Purpose: example schema for packet-injection-driven tc tests using Scapy and network namespaces. Important symbols/config: `plugins.requires` includes `nsPlugin` and `scapyPlugin`, `scapy` blocks define `iface/count/packet`, and verification uses structured `matchJSON` paths against `tc -j` output. Dependencies/integration: illustrates multi-plugin execution and JSON-path-based assertions. Risks/study notes: second example is intentionally failing/wrong-count style, useful for understanding negative verification behavior.
