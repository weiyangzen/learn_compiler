# Research: sources/bpf-next/drivers/misc/mei/hw.h

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hw.h`
Purpose: shared hardware/protocol ABI header covering timeouts, negotiated HBM versions/features, command IDs, statuses, and on-wire HBM/ext-header structures.

Important symbols/configuration:
- Timeout constants for ready/connect/HBM/PG/D0i3/MKHI flows.
- Driver-advertised HBM version `2.2` and feature-threshold version macros for PGI, DR, VT, GSC, capability, client DMA.
- HBM command IDs like `HOST_START_REQ_CMD`, `MEI_HBM_CAPABILITIES_REQ_CMD`, `MEI_HBM_CLIENT_DMA_MAP_REQ_CMD`.
- On-wire structs: `mei_msg_hdr`, `mei_bus_message`, `hbm_*` requests/responses, client properties, capability, notification, DMA setup/map, and extended header formats for VTAG and GSC.

Dependencies:
- Consumed across almost every file in this subset.

Integration role:
- Central protocol contract between MEI core, transport backends, and firmware.

Risks:
- Packed structure layouts are ABI-critical.
- `struct mei_msg_hdr` bitfields and extended-header size arithmetic are central to parsing correctness.
- Version-threshold macros directly affect feature enablement in `hbm.c`.

Study notes:
- This is the most important schema file for understanding the rest of the subsystem.
- Pay attention to the distinction between HBM control messages (`host_addr=me_addr=0`) and client messages.
