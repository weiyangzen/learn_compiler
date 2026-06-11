# Research: sources/bpf-next/drivers/spi/spi-brcmstb-qspi.c

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-brcmstb-qspi.c`
- Purpose: minimal SoC wrapper that binds Broadcom STB/MSPI/QSPI compatibles to the shared `bcm_qspi` core.
- Key symbols: `brcmstb_qspi_probe()` just calls `bcm_qspi_probe(pdev, NULL)`; `brcmstb_qspi_remove()` delegates to `bcm_qspi_remove()`. PM comes directly from exported `bcm_qspi_pm_ops`.
- Dependencies/integration: DT compatibles `"brcm,spi-brcmstb-qspi"` and `"brcm,spi-brcmstb-mspi"`, plus the common code in `spi-bcm-qspi.[ch]`.
- Risks: all behavior lives in the shared core, so wrapper-level debugging must usually jump immediately into `bcm_qspi_probe()` and the common IRQ/mem-op paths.
- Study notes: this file exists mainly to turn a reusable controller library into a loadable platform driver for one SoC family.
