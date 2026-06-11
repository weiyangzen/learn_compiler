# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/qos.h

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/qos.h`
- Purpose: QoS/HTB public definitions, limits, queue-map state, and API prototypes.
- Important symbols: `OTX2_QOS_MAX_LEAF_NODES`, `struct otx2_qos_cfg`, `struct otx2_qos`, `struct otx2_qos_node`, and helper prototypes for SQ enable/disable and queue lookup.
- Dependencies: NIX scheduler constants (`NIX_TXSCH_LVL_CNT`, `MAX_TXSCHQ_PER_FUNC`) from included common headers.
- Integration role: shared state contract for `qos.c`, `qos_sq.c`, and TC setup callers.
- Risks: fixed-size arrays and bitmaps make the supported QoS scale explicit; callers must respect `OTX2_QOS_MAX_LEAF_NODES`.
- Study notes: the `qid_to_sqmap` array is the link between logical QoS class queues and actual SQ/SMQ programming.
