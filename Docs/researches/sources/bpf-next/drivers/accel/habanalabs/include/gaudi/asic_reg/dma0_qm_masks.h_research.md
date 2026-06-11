# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_qm_masks.h

Source group: `group-000987-cba76c8b6af6`
Grouped report: `Docs/researches/groups/group-000987-cba76c8b6af6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_qm_masks.h`
- Purpose: auto-generated field definitions for Gaudi `DMA0_QM`, the queue-manager block serving primary queues, completion queues, command processor, arbiter, and clock-gating controls.
- Important symbols/configuration: `GLBL_CFG0/1` enable/stop/flush PQF/CQF/CP units; `GLBL_PROT` and `GLBL_ERR_CFG` control protection/error behavior; PQ and CQ families define base/size/PI/CI/credit/inflight fields; CP families define message bases, LDMA offsets, fence counters, current instruction, barrier config, and debug state; arbiter fields define crediting, master/slave routing, QoS, and error reporting.
- Dependencies: pairs with `dma0_qm_regs.h`; conceptually related to `qman_if.h` because both describe queue-manager-facing ABI pieces.
- Integration role: this is the low-level encoding needed to bring up queue rings, completion reporting, CP messaging, and arbitration for DMA0 submissions.
- Risks: the register families are highly indexed and not uniform: PQ has 4 instances, CQ/CP have 5, and some status/mask definitions have special `_4` variants. Off-by-one programming or using the wrong variant would be easy. Security-property registers also embed ASID/MMBP policy that higher layers must preserve.
- Study notes: fence overflow/underflow bits in global status expose CP synchronization failures; `CQ_CTL_*` packs repeat and control data together; the arbiter section is effectively a second subsystem inside the QM block, with 32 master-credit/status entries.
