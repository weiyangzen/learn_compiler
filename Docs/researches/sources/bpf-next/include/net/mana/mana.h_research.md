# Research: sources/bpf-next/include/net/mana/mana.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mana/mana.h`
Purpose: top-level MANA Ethernet driver contract and NIC command schema. Important symbols include queue/stat structs (`mana_txq`, `mana_rxq`, `mana_cq`, `mana_port_context`, `mana_context`), TX/RX OOB/CQE formats, queue sizing constants, RSS/hash definitions, ethtool stat containers, command enums, and request/response structs for vport, queue object, stats, and link configuration. Dependencies are XDP, net shaper, GDMA/HWC headers, ethtool/netdev/BPF/page-pool types; integration role is the shared definition layer for probe, queue provisioning, datapath, XDP, RSS, and hardware-stat interactions. Risks/study notes: many queue members are variable-length or counted arrays, so allocation size must match negotiated queue counts; TX/RX formats are ABI-facing “HW DATA”; several behaviors are feature-gated by capabilities such as short-form TX and coalescing.
