# Research: sources/bpf-next/drivers/infiniband/hw/irdma/ws.h

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/ws.h`
- Purpose: defines the minimal ABI for the iRDMA scheduler tree.
- Key symbols/deps: `enum irdma_ws_node_type`, `enum irdma_ws_match_type`, and `struct irdma_ws_node` carrying list links, parent pointer, firmware/LAN identifiers, traffic-class metadata, and bitfields `type_leaf`/`enable`.
- Risks/study notes: `abstraction_layer` and `l2_sched_node_id` exist here but are not manipulated in the visible `ws.c`; this header is the map for understanding which fields are software-only vs firmware/LAN-facing.
