# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-io.h

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-io.h`
- Purpose: thin MMIO wrapper layer for device-wide and link-tagged register access.
- Important symbols: `ddbreadl/ddbwritel`, `ddblreadl/ddblwritel`, `ddbcpyto/ddbcpyfrom`, `safe_ddbreadl()`.
- Integration: used across all `ddbridge` source files to centralize register access and tagged link offsets.
- Risks/study notes: `safe_ddbreadl()` converts `~0` reads to `0` after logging, which avoids propagating all-ones sentinel values but can mask the underlying bus fault after the first report.
