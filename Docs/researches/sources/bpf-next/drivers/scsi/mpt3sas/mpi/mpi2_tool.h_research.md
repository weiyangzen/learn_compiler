# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_tool.h

Source group: `group-003241-90d907e4c2d4`
Grouped report: `Docs/researches/groups/group-003241-90d907e4c2d4_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_tool.h`
- Purpose: service/diagnostic “toolbox” ABI plus diagnostic buffer post/release messages.
- Important symbols/configuration: tool IDs (`MPI2_TOOLBOX_*`) cover flash clean, memory move, diagnostic data upload, ISTWI/I2C access, beacon, diagnostic CLI, console text display, and MPI 2.6 backend PCIe lane margining. Each tool has a dedicated request layout but most share the generic `MPI2_TOOLBOX_REPLY`.
- Destructive/config-sensitive areas: `MPI2_TOOLBOX_CLEAN_REQUEST` exposes many erase/cleanup flags, including firmware regions, manufacturing pages, NVRAM/SEEPROM, full flash, and a product-specific bit. `MPI2_DIAG_BUFFER_POST_REQUEST` controls trace/snapshot/extended buffers via DMA address, length, release flags, and `ProductSpecific[23]`.
- Data-moving tools: diagnostic upload, ISTWI read/write, CLI, and lane margining all pair control fields with SGEs for host buffers. ISTWI is notable for mixed addressing semantics: `MsgFlags` selects index-vs-device-info addressing in MPI 2.6, while `Flags` handles auto reserve/release and page address bits.
- Dependencies: uses several SGE unions from other MPI headers and comments reference shared SGL flag constants. The lane-margining request uses `MPI25_SGE_IO_UNION`, so version-specific SGE choice matters here too.
- Integration role: these are maintenance/manufacturing hooks rather than normal I/O. Driver support here affects debugging, field service, firmware management, and backend signal-quality tooling rather than device discovery or data path.
- Risks: clean-tool flags can wipe persistent firmware/config state. Several request bodies contain large reserved or vendor-defined regions, so code must preserve layout exactly. MPI 2.0 and MPI 2.5 diagnostic CLI requests differ materially in the tail SGE representation.
- Study notes: organize this file into two halves: “toolbox commands” and “diagnostic buffer lifecycle.” The latter is smaller but often critical when tracing firmware issues.
