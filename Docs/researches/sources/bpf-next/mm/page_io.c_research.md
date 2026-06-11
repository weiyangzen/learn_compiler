# Research: sources/bpf-next/mm/page_io.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/page_io.c`
- **Purpose:** Central swap I/O implementation for swapfiles and swap block devices, covering activation, swapout, swapin, batching, zero-page elision, and zswap integration.
- **Important symbols/config:** `generic_swapfile_activate()` maps file blocks into swap extents; `swap_writeout()` decides among `folio_free_swap()`, `arch_prepare_to_swap()`, zeromap, zswap, memcg writeback policy, and `__swap_writepage()`; `swap_read_folio()` handles zeromap, zswap load, sync/async file/block-device reads; `struct swap_iocb` batches file-backed I/O via `swap_write_unplug()` / `__swap_read_unplug()`.
- **Dependencies:** Relies on block layer `bio`, address-space `a_ops->swap_rw`, zswap, memcg/blkcg association, swap metadata (`swap_info_struct`, swap entries), folio APIs, and VM event accounting.
- **Integration role:** Sits between reclaim/page fault paths and the actual backing store, abstracting differences between filesystem swap and raw block swap while keeping stats and folio state coherent.
- **Risks:** Large folios partially represented in zeromap are explicitly unsupported and force an error path; file-backed async completion must correctly dirty/clear reclaim bits on short writes; flag checks use `data_race()` because swap flags mutate non-atomically.
- **Study notes:** The zeromap path is a major optimization: zero-filled folios avoid I/O entirely and are reconstructed on swapin. The file-backed path batches contiguous folios in one `swap_iocb`, while bdev paths use one bio per folio.
