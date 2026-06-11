# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_regs.h

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_regs.h`
Purpose: shared register map and bit definitions for MT792x-family MAC, DMA, MIB, PM, USB, and PCIe blocks.

Important symbols/configuration: WFDMA queues and interrupt bits, MAC timing/MIB/AIRTIME registers, WTBL addressing, PM ownership registers, firmware state bits, USB UDMA controls, and various reset/status registers.

Dependencies/integration: foundational to every implementation file in this subset. The register naming structure mirrors hardware blocks (`TMAC`, `RMAC`, `MIB`, `WFDMA`, `UDMA`, `CONN_ON`), making it the register-reference companion to the shared logic.

Risks/study notes: some macros overlap family generations and transports, so consumers often gate behavior with `is_mt7925()`/`is_connac2()`. Understanding DMA/PM/reset flows requires cross-reading this file with `mt792x_dma.c` and `mt792x_usb.c`.
