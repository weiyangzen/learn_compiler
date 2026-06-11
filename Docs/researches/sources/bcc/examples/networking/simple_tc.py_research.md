# Research: sources/bcc/examples/networking/simple_tc.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/simple_tc.py`
- Purpose: smoke test for tc `SCHED_CLS` attachment via BCC and pyroute2.
- Key symbols/config: one-function BPF program always returns `1`; script creates a temporary veth pair, attaches the function to both ingress and egress-style qdiscs, then deletes the link.
- Integration/risk/study notes: primarily validates environment/tooling, not packet logic.
