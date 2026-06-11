# Research: sources/bpf-next/drivers/dma/qcom/Makefile

Source group: `group-001268-8fefb01e09ef`
Grouped report: `Docs/researches/groups/group-001268-8fefb01e09ef_research.md`

## `sources/bpf-next/drivers/dma/qcom/Makefile`
- **Purpose:** Object build map for Qualcomm DMA drivers.
- **Important symbols/configuration:** `obj-$(CONFIG_QCOM_BAM_DMA) += bam_dma.o` ties the BAM driver to its Kconfig symbol. HIDMA is split into multi-object aggregates (`hdma_mgmt-objs`, `hdma-objs`).
- **Dependencies:** Purely build integration with Kbuild; it assumes the object names match source file names and Kconfig symbols defined in `Kconfig`.
- **Integration role:** Selects which driver objects enter the kernel image/module build for Qualcomm DMA support.
- **Risks:** No logic risk in isolation; the main point is that BAM is a single-object driver while HIDMA is composite, which matters for source-to-binary mapping.
- **Study notes:** This file confirms that the visible BAM implementation is wholly in `bam_dma.c`.
