# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_cldma.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_cldma.c`
- Purpose: low-level CLDMA register programming helpers for the T7xx modem control path.
- Important symbols/configuration: register access helpers such as `t7xx_cldma_hw_init()`, `_restore()`, `_start_queue()`, `_resume_queue()`, `_stop_all_qs()`, `_irq_en/_irq_dis_*()`, `_tx_done()`, `_rx_done()`, and `_clear_ip_busy()`. Address mode is selected via `enum t7xx_hw_mode`.
- Dependencies/integration: pure MMIO layer used by higher-level CLDMA HIF code; relies on register definitions from `t7xx_cldma.h` and 64-bit non-atomic IO helpers.
- Risks/study notes: this file is hardware-contract code; ordering and exact register choice differ between AO/PDN bases and TX vs RX. Study together with the header to understand queue control and interrupt masking semantics.
