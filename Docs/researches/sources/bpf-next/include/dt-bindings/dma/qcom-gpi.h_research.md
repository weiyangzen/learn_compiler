# Research: sources/bpf-next/include/dt-bindings/dma/qcom-gpi.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/dma/qcom-gpi.h`
Purpose: small enum identifying protocol type for Qualcomm GPI DMA usage. Important symbols are `QCOM_GPI_SPI`, `QCOM_GPI_UART`, and `QCOM_GPI_I2C`. Dependencies/integration: DT probably tags a GPI engine instance or channel with the protocol-specific firmware/driver mode. Risks/study notes: not a channel index; this is a mode selector.
