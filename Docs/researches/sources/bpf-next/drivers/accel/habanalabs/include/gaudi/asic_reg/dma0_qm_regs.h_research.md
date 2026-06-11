# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_qm_regs.h

Source group: `group-000987-cba76c8b6af6`
Grouped report: `Docs/researches/groups/group-000987-cba76c8b6af6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_qm_regs.h`
- Purpose: auto-generated MMIO offsets for the Gaudi `DMA0_QM` block.
- Important symbols/configuration: offsets cover global config/status, four PQ instances, five CQ instances, five CP message/LDMA/fence/status instances, a large arbitration sub-block, CGM/local-range controls, indirect APB gateway registers, and error-address/data capture.
- Dependencies: intended to be consumed with `dma0_qm_masks.h`; queue entry formats themselves come from `qman_if.h`.
- Integration role: establishes the hardware register layout used by queue-management and command-submission code for DMA0.
- Risks: the address space is large and indexed; software must keep queue-index assumptions synchronized with the hardware register families. The indirect gateway (`IND_GW_APB_*`) is especially sensitive because command/data/status sequencing is split across multiple registers.
- Study notes: naming makes the queue topology visible:
  `PQ_*_0..3` implies four submission queues.
  `CQ_*_0..4` and `CP_*_0..4` imply five completion/processor contexts.
  The arbitration block begins around `0x508A00`, clearly separated from the core queue state.
