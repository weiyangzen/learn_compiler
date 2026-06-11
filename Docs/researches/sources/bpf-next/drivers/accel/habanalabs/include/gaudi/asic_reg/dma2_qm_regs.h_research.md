# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma2_qm_regs.h

Source group: `group-000988-9797cf90a62a`
Grouped report: `Docs/researches/groups/group-000988-9797cf90a62a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma2_qm_regs.h`
- Purpose: auto-generated MMIO map for `DMA2_QM` (`QMAN`) at base `0x548000`.
- Important symbols/configuration: same queue-manager structure as DMA1: global config/security/status, four producer queues (`PQ_*`), five completion queues (`CQ_*`), command-processor registers (`CP_*`) for message bases, fences, current instruction and barriers, then arbitration (`ARB_*`) and fabric/range/error support registers.
- Dependencies: standalone macro header; meaningful use depends on external code that understands register fields, queue formats, and MMIO access sequencing.
- Integration role: supplies the fixed register offsets for the DMA2 submission/completion/arbitration path, likely paired with the separate `DMA2_CORE` engine definitions.
- Risks: the file is nearly isomorphic to other `*_qm_regs.h` variants except for address base, so wrong-header inclusion is a realistic maintenance hazard; the repeated indexed resources can also hide off-by-one queue selection mistakes.
- Study notes: compare against other `DMAx_QM` headers by base address only; structurally this is the same hardware template reused per DMA instance.
