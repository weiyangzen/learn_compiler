# Research: sources/bpf-next/include/linux/platform_data/usb-musb-ux500.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/usb-musb-ux500.h`
Purpose: Ux500 MUSB board-data API. Key symbols: `UX500_MUSB_DMA_NUM_RX_TX_CHANNELS`, `struct ux500_musb_board_data` with DMA param arrays and filter callback, plus `ux500_add_usb()`. Depends on DMAengine; integration role is registering an MUSB instance with DMA channel filtering and per-direction DMA parameters. Risks/study: helper takes raw base/IRQ and DMA config arrays, so legacy board code owns resource correctness.
