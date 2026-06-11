# Research: sources/bpf-next/drivers/net/fddi/defxx.h

Source group: `group-002677-130f9b68627c`
Grouped report: `Docs/researches/groups/group-002677-130f9b68627c_research.md`

## `sources/bpf-next/drivers/net/fddi/defxx.h`
- Purpose: hardware/firmware ABI header for `defxx.c`, defining PDQ/EISA/PFI registers, descriptor layouts, DMA command formats, counters, and the driver-private board structure.
- Important symbols/config: alignment constants (`PI_ALIGN_*`), command IDs (`PI_CMD_*`), port control/status bits (`PI_PCTRL_*`, `PI_PSTATUS_*`), descriptor formats (`PI_RCV_DESCR`, `PI_XMT_DESCR`, `PI_DESCR_BLOCK`), bus register maps for EISA/PCI/TC, PRH bytes (`DFX_PRH*`), and driver status codes (`DFX_K_*`).
- Dependencies: kernel integer/FDDI/net types, endianness selection via `__BIG_ENDIAN`, and DMA/net structures such as `struct sk_buff`, `dma_addr_t`, and `struct fddi_statistics`.
- Integration role: every DMA buffer and register write in `defxx.c` depends on these exact layouts; `DFX_board_t` is the central per-device state object, bundling DMA memory, ring cursors, CAM/filter state, statistics, bus handles, and synchronization.
- ABI-sensitive details: `PI_DMA_CMD_REQ/PI_DMA_CMD_RSP` unions overlay all firmware commands on fixed 512-byte buffers; producer/consumer unions change field order by host endianness; constants like `RCV_BUFF_K_*` and `PI_CMD_ADDR_FILTER_K_SIZE` directly shape packet and CAM handling.
- Risks: this file encodes hardware-visible layouts without compile-time size assertions, so any structure drift would be catastrophic; many hardware addresses are ultimately consumed as 32-bit descriptor fields even though the driver stores `dma_addr_t`; endianness handling is explicit but fragile because correctness depends on exact bitfield ordering in the unions.
- Study notes: start with `DFX_board_t`, then the descriptor/consumer block definitions, then the command buffer unions; that gives the shortest path to understanding how `defxx.c` moves between host memory, firmware commands, and interrupt-visible state.
