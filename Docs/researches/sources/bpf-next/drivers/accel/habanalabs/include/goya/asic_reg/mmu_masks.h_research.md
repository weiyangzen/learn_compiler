# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mmu_masks.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mmu_masks.h`
Bitfield definitions for the Goya MMU block. Key fields configure input FIFO thresholds per requester (`PCI`, `PSOC`, `DMA`, `CPU`, `MME`, `TPC`, `OTHER`), MMU enable, weak/strong ordering per client, feature enables (VA ordering, hop offset, trace, etc.), VA ordering masks, DDR size, address scrambler settings, memory-init busy state, SPI interrupt mask/cause, and captured page/access fault addresses with validity bits.

Dependencies are on `mmu_regs.h` for raw offsets and on driver code that manages page tables and memory ordering policy. Integration role is system-wide memory translation/control, especially for MME/TPC/client traffic into device memory. Risks: ordering and feature bits affect global correctness and performance; captured fault registers are split across high/low address pieces and require careful reconstruction; requester-specific threshold fields imply tuning sensitivity. Study note: this header explicitly names MME and TPC as MMU clients, which ties the accelerator execution blocks to a shared translation/ordering subsystem.
