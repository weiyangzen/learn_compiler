# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/pio.h

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/pio.h`
- Purpose: PIO register definitions, queue structures, helpers, and CONFIG-gated stubs.
- Important symbols: FIFO register offsets (`B43legacy_PIO_TXCTL`, `...RXDATA`), control bits (`WRITELO`, `COMPLETE`, `SUSPEND`), queue sizing constants, `struct b43legacy_pioqueue`, and inline MMIO accessors `b43legacy_pio_read/write()`.
- Dependencies/integration: shared by `pio.c` and any caller switching between DMA and PIO; the `#ifdef CONFIG_B43LEGACY_PIO` split preserves buildability when PIO support is disabled.
- Risks: fixed cache sizing (`B43legacy_PIO_MAXTXPACKETS` = 256) and opaque device queue limits must stay consistent with cookie width and runtime accounting.
- Study notes: the struct fields mirror queue lifecycle states: free, software queued, and hardware running.
