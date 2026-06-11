# Research: sources/bpf-next/drivers/dma/qcom/qcom_adm.c

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/qcom/qcom_adm.c`
- Purpose: Qualcomm ADM DMAEngine slave driver using command-list descriptors for flow-controlled and non-flow-controlled peripheral transfers.
- Important symbols/configuration: extensive ADM register macros; hardware descriptor structs `adm_desc_hw_box` and `adm_desc_hw_single`; runtime descriptor wrapper `adm_async_desc`; per-channel state in `adm_chan`.
- Dependencies: DMAEngine/virt-dma, DT DMA translation, clocks/resets, Qualcomm ADM peripheral config (`<linux/dma/qcom_adm.h>`).
- Integration role: `adm_dma_probe()` resets/configures the controller, creates 16 virtual channels, registers a DT DMA controller, and uses `adm_prep_slave_sg()` to build a DMA-mapped command pointer list consumed by hardware. IRQ handler reads per-channel result registers, completes current descriptor, and starts the next.
- Risks: visible macro issue `ADM_CI_OFFS(ci) (ADM_CHAN_OFF(ci))` references an undefined macro name, which looks compile-breaking in this file as shown; `common.directions = BIT(DMA_DEV_TO_MEM | DMA_MEM_TO_DEV)` appears to collapse two directions into one bit instead of OR-ing two bits; residue reporting only distinguishes “queued full length” vs “in progress 0”.
- Study notes: flow-controlled transfers use box descriptors chunked by burst/row limits plus optional trailing single descriptor; non-flow-controlled transfers are split only by `ADM_MAX_XFER`; command list entry points to the descriptor array via bus address shifted right by 3.
