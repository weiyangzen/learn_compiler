# Research: sources/bpf-next/drivers/dma/ti/edma.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/edma.c`
Large TI EDMA3 DMAEngine driver covering slave SG, cyclic, memcpy, and interleaved modes, plus error/interrupt handling, DT/platform-data setup, queue priority, and PaRAM slot management. Key structures are `edmacc_param` (hardware PaRAM), `edma_pset`, `edma_desc`, `edma_chan`, `edma_cc`, and `edma_tc`; much of the design revolves around allocating/linking PaRAM slots and feeding them through `virt-dma`. Dependencies include DMAEngine/virt-dma, runtime PM, OF DMA translation, optional crossbar event programming, and SoC info from `linux/platform_data/edma.h`. Integration role: abstracts EDMA channels/queues/slots, supports both legacy and newer TPCC bindings, optionally splits memcpy into a separate DMA device, and handles hardware-triggered vs software-triggered channels. Risks/study points: residue accounting is complicated and differentiated for cyclic/SG/polled cases, long SG lists are chunked into `MAX_NR_SG` and rely on intermediate interrupts plus `missed` recovery, slot/channel reservation semantics are central to correctness, and DT setup can mutate xbar routing as a side effect in legacy mode.
