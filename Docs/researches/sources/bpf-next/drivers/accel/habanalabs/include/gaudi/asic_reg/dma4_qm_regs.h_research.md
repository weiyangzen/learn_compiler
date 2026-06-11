# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma4_qm_regs.h

Source group: `group-000988-9797cf90a62a`
Grouped report: `Docs/researches/groups/group-000988-9797cf90a62a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma4_qm_regs.h`
- Purpose: auto-generated queue-manager register map for `DMA4_QM` at base `0x588000`.
- Important symbols/configuration: global queue-manager controls, four PQ register banks, five CQ register banks, command-processor message/fence/barrier/debug blocks, arbitration weights/credits/status, and supporting CGM/range/APB/error registers.
- Dependencies: no direct code dependencies beyond inclusion; operational meaning lives in surrounding driver logic and hardware spec.
- Integration role: used wherever driver code needs hardcoded offsets for DMA4 queue setup, completion handling, fence management, or arbitration tuning.
- Risks: duplicated structure across all `QM` headers increases the chance of selecting the wrong header in shared code paths; indexed resources also require careful queue-number matching with software data structures.
- Study notes: if reviewing queue logic, this header is best read by subsystem rather than linearly; the late `ARB_*` cluster is the scheduler-facing part of the block.
