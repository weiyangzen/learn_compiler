# Research: sources/bpf-next/drivers/mmc/core/sdio_io.c

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sdio_io.c`
Purpose: exported SDIO client-driver API for claiming the host, enabling functions, setting block size, aligned I/O sizing, byte/word/long accessors, FIFO/memory transfers, F0 access, and PM/retune coordination. Important symbols: `sdio_claim_host()`, `sdio_enable_func()`, `sdio_set_block_size()`, `sdio_align_size()`, `sdio_memcpy_{from,to}io()`, `sdio_readsb()/writesb()`, `sdio_readb/w/l()`, `sdio_f0_readb/writeb()`, `sdio_set_host_pm_flags()`, retune helpers. Dependencies: lower-level CMD52/CMD53 helpers in `sdio_ops.c`, host limits (`max_blk_size`, `max_blk_count`, `max_seg_size`), and card quirk bits. Integration role: primary stable service layer consumed by SDIO function drivers such as `sdio_uart.c`. Risks: helpers assume host is claimed where documented but do not enforce it; transfer splitting logic can alter request shapes based on host/card quirks; F0 writes are intentionally restricted to 0xF0-0xFF unless card is lenient. Study notes: `_sdio_align_size()` is explicitly called legacy/heuristic code, so it is performance tuning rather than protocol correctness.
