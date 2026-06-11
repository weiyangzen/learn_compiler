# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/pio.c

Source group: `group-002777-719a6b959a3d`
Grouped report: `Docs/researches/groups/group-002777-719a6b959a3d_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/pio.c`
Purpose: implements PIO-mode frame transmit/receive paths for b43 as an alternative to DMA, including queue setup/teardown, TX scheduling, TX status completion, RX polling, and suspend/resume.

Important symbols/configuration: cookie encoding is central (`generate_cookie`, `parse_cookie`): upper 4 bits identify the PIO queue, lower 12 bits identify the packet slot. Queue MMIO base selection depends on `core_rev` via `index_to_pioqueue_base`, `pio_txqueue_offset`, and `pio_rxqueue_offset`. TX path splits on hardware revision: rev `< 8` uses 16-bit writes, rev `>= 8` uses 32-bit writes (`tx_write_2byte_queue` / `tx_write_4byte_queue` and matching frame functions). Queue accounting uses `buffer_size`, `buffer_used`, `free_packet_slots`, and `stopped`.

Dependencies: includes local driver headers `b43.h`, `pio.h`, `dma.h`, `main.h`, `xmit.h`; calls into shared helpers such as `b43_generate_txhdr`, `b43_block_read/write`, `b43_rx`, `b43_fill_txstatus_report`, `b43_stop_queue`, `b43_wake_queue`, `b43_dma_direct_fifo_rx`, and mac80211 skb/status APIs.

Integration role: this is the operational glue between mac80211 skbs and hardware FIFO MMIO. `b43_pio_init/free` wire the subsystem into device bringup/teardown; `b43_pio_tx`, `b43_pio_handle_txstatus`, and `b43_pio_rx` are the live data path.

Risks: queue buffer sizing for rev `>= 8` uses a hardcoded `1920` with an explicit `FIXME`, so capacity logic may be approximate. Cookie decoding assumes static queue mapping and valid slot lifetime. RX is polling-style with retry loops/timeouts and count guard; malformed headers or MMIO desync can cause drops or long loops.

Study notes: follow one packet end-to-end: `b43_pio_tx` -> `pio_tx_frame` -> status completion in `b43_pio_handle_txstatus`. On RX, the framing contract is “read firmware RX header, validate, pad as expected by upper layers, then hand to `b43_rx`”.
