# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/streaming_to_mipi_defs.h

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/streaming_to_mipi_defs.h`
Purpose: bit-position definitions for a streaming-to-MIPI word layout. Fields cover valid bits, SOL/EOL/SOF/EOF markers, channel-id LSB, and data-A LSB.

Integration role: shared hardware/protocol layout metadata for stream formatting or simulation code. Risk/study note: there are no masks/helpers here, only bit positions, so consumers must reconstruct packing carefully.
