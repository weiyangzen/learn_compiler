# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ring.h

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ring.h`
- Purpose: ring descriptor-side data structures and public ring helpers.
- Important symbols/config: `struct aq_rxpage`; packed `struct aq_ring_buff_s` which multiplexes RX metadata, TX context, and EOP ownership; per-ring RX/TX stats structs; `struct aq_ring_s`; `struct aq_ring_param_s`; inline helpers `aq_ring_next_dx` and `aq_ring_avail_dx`.
- Dependencies/integration: central contract between generic ring code and hardware backends that fill/consume descriptors.
- Risks/study notes: `aq_ring_buff_s` packing and unions are performance-driven and easy to misread; the same fields mean different things for SOP/EOP/context descriptors; `aq_ring_avail_dx` semantics are critical for queue-stop thresholds and must match producer/consumer wrap rules.
