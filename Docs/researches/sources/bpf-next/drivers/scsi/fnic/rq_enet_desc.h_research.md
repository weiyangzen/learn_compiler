# Research: sources/bpf-next/drivers/scsi/fnic/rq_enet_desc.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/rq_enet_desc.h`
Purpose: descriptor encoding/decoding helpers for FNIC Ethernet receive queue entries. Important symbols: `struct rq_enet_desc` layout, SOP/type enum `rq_enet_type_types`, bit widths/masks for address/length/type fields, and inline codec helpers `rq_enet_desc_enc()` / `rq_enet_desc_dec()`. Dependencies/integration: used by RX queue management code to populate DMA descriptors in the format hardware expects; depends on kernel endian helpers. Risks/study notes: the 14-bit length and 2-bit type packing are ABI-critical; callers must pre-validate lengths because helpers mask rather than reject overflow.
