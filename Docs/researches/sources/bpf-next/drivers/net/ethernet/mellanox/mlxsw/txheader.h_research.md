# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/txheader.h

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/txheader.h`
- Purpose: defines the mlxsw transmit-header bitfield layout and related constants for CPU-to-switch packet injection.
- Important symbols: `MLXSW_ITEM32(tx, hdr, ...)` field definitions describe version, control/data mode, protocol, router/FID validity, switch partition, control traffic class, destination port/MID, FID, and packet type. Constants include `MLXSW_TXHDR_LEN`, version/protocol/type enums, and class IDs.
- Dependencies: relies on `MLXSW_ITEM32` macro infrastructure from elsewhere; no standalone code here.
- Integration role: serves as binary-tooling/ABI documentation for code that builds TX headers for control or data packets.
- Risks: this is hardware wire-format documentation embedded as macros; field offsets and semantics are fixed and mistakes are hard to detect at compile time.
- Study notes: comments are the main value here; treat this header as the authoritative bitfield map for any packet injection path.
