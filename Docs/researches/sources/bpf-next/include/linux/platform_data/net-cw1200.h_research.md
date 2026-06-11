# Research: sources/bpf-next/include/linux/platform_data/net-cw1200.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/net-cw1200.h`
Purpose: CW1200 Wi-Fi platform data for SPI and SDIO variants. Key symbols: `cw1200_platform_data_spi`, `cw1200_platform_data_sdio`, lengthy usage examples, and `cw1200_sdio_set_platform_data()`. Integration role is board-provided power/clock control, MAC address, firmware data file, IRQ, and reference clock. Risks/study: examples are valuable because the API is otherwise implicit; `ref_clk` is marked required in both modes.
