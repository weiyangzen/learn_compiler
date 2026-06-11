# Research: sources/bpf-next/drivers/dma/qcom/Kconfig

Source group: `group-001268-8fefb01e09ef`
Grouped report: `Docs/researches/groups/group-001268-8fefb01e09ef_research.md`

## `sources/bpf-next/drivers/dma/qcom/Kconfig`
- **Purpose:** Build-time configuration entries for Qualcomm DMA drivers under `drivers/dma/qcom/`.
- **Important symbols/configuration:** Defines `QCOM_ADM`, `QCOM_BAM_DMA`, `QCOM_GPI_DMA`, `QCOM_HIDMA_MGMT`, and `QCOM_HIDMA`, with architecture/OF/IOMEM dependencies and `DMA_ENGINE` / `DMA_VIRTUAL_CHANNELS` selects where needed.
- **Dependencies:** `QCOM_BAM_DMA` explicitly requires `ARCH_QCOM` or `COMPILE_TEST && OF && ARM`; `QCOM_ADM` forbids `PHYS_ADDR_T_64BIT`; GPI is `ARCH_QCOM` only. BAM and GPI both select virtual channels.
- **Integration role:** This file controls which Qualcomm DMA backends are compiled and which DMAengine support layers get pulled in automatically.
- **Risks:** Kconfig constraints encode hardware assumptions; for example, `QCOM_ADM` excluding 64-bit `phys_addr_t` is a visible portability limit. GPI indentation uses spaces instead of the surrounding tab style, but functionally it still defines the symbol.
- **Study notes:** For the provided sources, `CONFIG_QCOM_BAM_DMA` is the relevant switch enabling `bam_dma.o`.
