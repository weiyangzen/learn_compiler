# Research: sources/bcc/examples/networking/distributed_bridge/tunnel_mesh.c

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/distributed_bridge/tunnel_mesh.c`
- Purpose: tc classifiers for mesh mode, where forwarding keys include both VNI and remote IPv4.
- Key symbols/config: `tunkey2if`, `if2tunkey`, and `conf`; ingress maps tunnel metadata to a local interface and marks `skb->tc_index = 1`, while egress avoids looping externally sourced packets back into the tunnel.
- Integration/risk/study notes: simpler than multicast mode because no MAC learning is done in BPF; loop suppression hinges entirely on `tc_index`.
