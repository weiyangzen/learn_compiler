# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/rq_enet_desc.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/rq_enet_desc.h`
Purpose: wire-format definition and encoder/decoder for a 16-byte ENIC receive queue descriptor.
Important symbols/configuration: `struct rq_enet_desc` contains DMA `address` and packed `length_type`. `RQ_ENET_LEN_BITS` is 14 and `RQ_ENET_TYPE_BITS` is 2. `rq_enet_desc_enc()` and `rq_enet_desc_dec()` pack/unpack length/type fields.
Dependencies/integration: used by `enic_queue_rq_desc()` and generic RQ posting logic; format must match device DMA expectations.
Risks: length is capped to 14 bits; callers must not exceed hardware limits. No validation is performed on type values beyond masking.
Study notes: this is a compact hardware ABI header; correctness depends on endian conversions and bitfield packing staying exact.
