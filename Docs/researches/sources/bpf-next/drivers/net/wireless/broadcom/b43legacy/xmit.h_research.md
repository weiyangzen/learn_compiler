# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/xmit.h

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/xmit.h`
- Purpose: TX/RX descriptor, PLCP, and status structure definitions plus helper macros.
- Important symbols: `struct b43legacy_txhdr_fw3`, `struct b43legacy_rxhdr_fw3`, `struct b43legacy_txstatus`, `struct b43legacy_hwtxstatus`, PHY/MAC TX control bit definitions, RX status bitfields, and key-index conversion helpers.
- Dependencies/integration: consumed by `xmit.c`, `pio.c`, and DMA-side code not shown here; it is effectively the internal ABI between host driver and old firmware/PIO/DMA status streams.
- Risks: packed wire structures and bitfields must match firmware expectations exactly; the key-index conversion helpers depend on firmware revision thresholds embedded in the driver.
- Study notes: keep this open while reading `pio.c` and `xmit.c`; many raw header sizes and bit tests come from here.
