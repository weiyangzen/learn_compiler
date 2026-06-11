# Research: sources/bpf-next/include/video/mipi_display.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/mipi_display.h`
Purpose: symbolic constants for MIPI display protocols, especially DSI packet types and DCS commands. It provides anonymous-enum definitions for processor-to-peripheral and peripheral-to-processor DSI transactions, DCS opcodes, and the `MIPI_DCS_PIXEL_FMT_*` constants. Integration role is shared protocol vocabulary across host, bridge, and panel code; risks are namespace crowding from anonymous enums and spec-version drift called out in comments for some commands. Study note: keep DSI packet-type constants separate from DCS command constants when tracing call sites, because both are plain numeric opcodes.
