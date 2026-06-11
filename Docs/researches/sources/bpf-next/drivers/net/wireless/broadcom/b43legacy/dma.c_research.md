# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/dma.c

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/dma.c`
Purpose: legacy DMA engine implementation: ring allocation, descriptor programming, RX replenishment, TX submission, TX completion handling, and suspend/resume.  
Important symbols/configuration: 32-bit DMA descriptor helpers (`op32_*`), slot accounting, `priority_to_txring()` queue mapping, controller reset/setup/cleanup, RX buffer setup, cookie generation/parsing, `dma_tx_fragment()`, `b43legacy_dma_tx()`, completion logic in `b43legacy_dma_handle_txstatus()`, and RX processing in `b43legacy_dma_rx()`.  
Dependencies/integration: bound to `dma.h` register/descriptor definitions, `main.c` init/start paths, `xmit.h` TX header builder, mac80211 TX status callbacks, and SSB DMA translation bits.  
Risks/study notes: code is highly stateful and ring-order sensitive; `priority_to_txring()` currently hardwires TX ring 1 despite a fuller mapping below it; bounce buffers are used when DMA addresses are out of supported range; status completion logic mirrors retry accounting from TX header generation and must stay consistent.
