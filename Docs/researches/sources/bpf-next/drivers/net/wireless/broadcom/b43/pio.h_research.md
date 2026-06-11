# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/pio.h

Source group: `group-002777-719a6b959a3d`
Grouped report: `Docs/researches/groups/group-002777-719a6b959a3d_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/pio.h`
Purpose: PIO subsystem header defining queue register layouts, queue metadata structs, MMIO accessors, and public PIO entry points.

Important symbols/configuration: separate register definitions exist for queue revisions `<=7` (`B43_PIO_*`) and `>=8` (`B43_PIO8_*`), especially TXCTL/RXCTL layout and data register width. `B43_PIO_MAX_NR_TXPACKETS` fixes the software slot array at 32. `struct b43_pio_txqueue` tracks buffer accounting, stop state, mac80211 priority, per-slot metadata, and cached core revision; `struct b43_pio_rxqueue` is much smaller.

Dependencies: includes `b43.h` plus kernel list/skbuff/io/interrupt types. Inline accessors are thin wrappers over generic device MMIO helpers `b43_read16/32` and `b43_write16/32`.

Integration role: shared contract for `pio.c` and any caller invoking `b43_pio_init`, `b43_pio_tx`, RX/status handling, or suspend/resume. The header also encodes the hardware register ABI used by the implementation.

Risks: the dual 16-bit/32-bit register interface means callers must always branch on queue revision consistently. `buffer_size`/`buffer_used` are `u16`, so assumptions about queue capacity stay narrow.

Study notes: read this before `pio.c`; it explains why the implementation has two nearly parallel fast paths and how packet-slot bookkeeping is structured.
