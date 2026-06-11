# Research: sources/bpf-next/include/linux/if_rmnet.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_rmnet.h`
- Purpose: wire-layout definitions for Qualcomm RMNET MAP framing and checksum offload metadata.
- Important symbols: `struct rmnet_map_header`, DL/UL checksum headers/trailers, v5 checksum header, and bit masks like `MAP_PAD_LEN_MASK`, `MAP_CSUM_UL_*`, `MAPV5_HDRINFO_*`.
- Dependencies/integration: lightweight types plus bit macros; intended for RMNET drivers and datapath parsers.
- Risks: structures are byte-aligned and format-sensitive. The flags mix padding, command/data, next-header, and checksum semantics, so parser bugs can corrupt framing.
- Study notes: understand the distinction between classic MAP checksum headers and MAPv5 header chaining.
