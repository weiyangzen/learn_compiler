# Research: sources/bpf-next/drivers/net/arcnet/arc-rawmode.c

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/arcnet/arc-rawmode.c`
- **Purpose:** ARCNET “raw mode” encapsulation with no soft headers beyond the hardware ARCNET framing.
- **Important symbols:** `rx()`, `build_header()`, `prepare_tx()`, and `rawmode_proto`; init registers this proto into `arc_proto_map`, `arc_bcast_proto`, and `arc_proto_default`.
- **Dependencies:** ARCNET core interfaces from `arcdevice.h`, SKB allocation, card buffer copy hooks via `lp->hw.copy_*`.
- **Integration role:** Supplies one `ArcProto` implementation for the core’s pluggable protocol map.
- **Risks:** Offset/length calculations depend on ARCNET packet size conventions (`MTU`, `MinTU`, `XMTU`). It defaults unclaimed protocol slots to raw mode during init, which changes fallback behavior globally.
- **Study notes:** RX copies only the available soft-header prefix from the card buffer and reconstructs the rest by a second card read if needed.
