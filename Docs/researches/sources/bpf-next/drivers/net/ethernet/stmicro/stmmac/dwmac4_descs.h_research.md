# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_descs.h

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_descs.h`
- Bitfield header for DWMAC4 descriptor layouts: normal/context TX fields (`TDES2/3/4/5`), normal RX writeback/read fields (`RDES0..3`), ownership bits, checksum/timestamp flags, buffer-valid bits, and exported ops declarations.
- Integration role is purely structural but critical: all descriptor encode/decode in `dwmac4_descs.c` relies on these masks matching hardware exactly. Study note: several masks reuse the same word for read vs writeback formats, so caller context matters.
