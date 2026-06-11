# Research: sources/bpf-next/net/dsa/conduit.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/conduit.c`
- Purpose: manages the CPU-facing conduit netdev used by a DSA tree, including setup/teardown, ethtool aggregation, MTU/promiscuity handling, LAG use, and sysfs tagger switching.
- Important symbols: `dsa_conduit_setup/teardown`, `dsa_conduit_lag_setup/teardown`, `__dsa_conduit_hwtstamp_validate`, sysfs attribute `tagging`.
- Dependencies/integration: uses `dsa_port`, switch-tree/tagger state, sysfs, ethtool ops, device links, netdev LAG helpers, and tag driver lookup/change via `dsa_tree_change_tag_proto`.
- Behavior: wraps the original conduit ethtool ops, appends DSA-port stats/strings with `sXX_pXX_` prefixes, forces conduit promiscuity when taggers need it, adjusts MTU for tag overhead, and exposes a writable `dsa/tagging` attribute.
- Risks/study notes: setup mutates MTU/promiscuity before sysfs creation and must unwind carefully; tagger change uses module references that must be balanced; PTP hardware timestamping is explicitly denied on the conduit when any switch port in the tree supports it directly.
