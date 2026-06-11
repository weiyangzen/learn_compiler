# Research: sources/bpf-next/drivers/dma/sf-pdma/sf-pdma.h

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/sf-pdma/sf-pdma.h`
- Purpose: register definitions, constants, and internal structs for the SiFive PDMA driver.
- Important symbols/configuration: register offsets and control bits, retry policy `MAX_RETRY`, `SF_PDMA_REG_BASE(ch)` macro, `struct pdma_regs`, `struct sf_pdma_desc`, `struct sf_pdma_chan`, `struct sf_pdma`, and quirk carrier `struct sf_pdma_driver_platdata`.
- Dependencies: DMAEngine core, virt-dma, driver implementation in `sf-pdma.c`.
- Integration role: centralizes the hardware programming model and runtime channel/device layout used by probe, submission, IRQ, and cleanup code.
- Risks: several channel fields (`cfg`, `attr`, `dma_dev_addr`, `dma_dev_size`, PM state) are provisioned but unused in the visible implementation, suggesting incomplete slave-mode support or reserved expansion.
- Study notes: address/size registers are 64-bit, hence the local `readq`/`writeq` shims in the C file.
