# Research: sources/bpf-next/include/linux/platform_data/spi-s3c64xx.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/spi-s3c64xx.h`
Purpose: Samsung S3C64xx SPI controller platform-data API. Key symbols: `s3c64xx_spi_csinfo`, `s3c64xx_spi_info`, platform-data setter/cfg externs, and `s3c64xx_spi0_pdata`. Integration role is configuring clock source, CS count, GPIO mux, optional polling, and per-slave feedback delay. Risks/study: comments show `controller_data` points at per-chipselect info, so per-device and per-controller data are split.
