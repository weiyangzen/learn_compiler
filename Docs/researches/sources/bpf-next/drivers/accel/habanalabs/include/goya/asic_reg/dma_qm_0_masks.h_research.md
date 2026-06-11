# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_0_masks.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_0_masks.h`
Bitfield layout for DMA queue manager 0 (`QMAN` prototype). It covers global enable/stop/protection/error bits, secure/non-secure properties, queue state, producer queue (PQ) setup/push/status/rate limiting, completion queue (CQ) setup/status/rate limiting, and command-processor (CP) message/fence/debug fields.

Important symbols include global control fields (`GLBL_CFG0/1`, `GLBL_PROT`, `GLBL_ERR_CFG`), queue capacity/inflight controls (`PQ_CFG1`, `CQ_CFG1`), direct push descriptors (`PQ_PUSH0..3`), and CP fence/status fields. Dependencies are structural: these masks interpret `dma_qm_0_regs.h` and are later composed into higher-level convenience macros in `goya_masks.h`. Risks: this header mixes multiple sub-engines inside one QMAN block, so consumers must not treat all fields as DMA datapath controls; queue pointers, sizes, and inflight limits are raw numeric fields with no validation here. Study note: this is the most semantically rich mask file in the subset because `goya_masks.h` builds many convenience masks from it.
