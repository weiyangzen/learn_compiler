# Research: sources/bpf-next/include/dt-bindings/dma/jz4780-dma.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/dma/jz4780-dma.h`
Purpose: request-type IDs for JZ4780 DMA controller DRTn programming. Important symbols map peripherals and directions to request numbers, covering I2S, SADC, UARTs, SSI, MSC, PCM, SMBus, and DES. Dependencies/integration: DT DMA specifiers or platform code use these values so the DMA engine routes requests to the correct peripheral handshake. Risks/study notes: values are hardware register encodings, not generic channel indices; TX/RX direction mistakes are easy and harmful.
