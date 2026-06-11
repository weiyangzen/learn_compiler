# Research: sources/bcc/examples/networking/distributed_bridge/tunnel.c

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/distributed_bridge/tunnel.c`
- Purpose: tc classifier pair implementing multicast VXLAN bridge learning and forwarding.
- Key symbols/config: `vni2if`, `mac2host`, and singleton `conf` maps; `handle_ingress()` learns `(src MAC, tenant ifindex) -> host` from tunnel metadata, `handle_egress()` looks up destination MAC and sets tunnel key before redirecting to the encapsulation interface.
- Integration/risk/study notes: relies on `bcc/proto.h` parsing helpers and tc clone-redirect semantics; broadcast fallback is represented by MAC `0xFFFFFFFFFFFF`, so unknown-unicast behavior is simplistic.
