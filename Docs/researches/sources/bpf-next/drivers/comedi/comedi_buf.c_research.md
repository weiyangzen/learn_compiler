# Research: sources/bpf-next/drivers/comedi/comedi_buf.c

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/comedi/comedi_buf.c`
- Purpose: page-backed asynchronous ring-buffer implementation for Comedi, including allocation, DMA/non-DMA backing, mmap lifetime management, byte/sample accounting, and sample munging.
- Important symbols: `struct comedi_buf_map` refcounting via `kref`; `comedi_buf_map_alloc()` chooses `dma_alloc_coherent()` vs `get_zeroed_page()`; `_comedi_buf_write_alloc/free()` and `_comedi_buf_read_alloc/free()` update monotonic counters; `comedi_buf_write_samples()`/`comedi_buf_read_samples()` are higher-level exported helpers.
- Concurrency model: buffer state lives in `struct comedi_async`; fast paths use monotonic counts plus `smp_mb()/smp_rmb()/smp_wmb()` barriers instead of coarse locking; callers normally hold a “subdevice running” reference via `comedi_get_is_subdevice_running()`.
- Dependencies: `comedidev.h` types/macros, `comedi_internal.h`, DMA API, vmalloc/page allocation primitives.
- Integration role: used by `comedi_fops.c` for read/write/mmap and by low-level drivers that push/pull acquisition samples.
- Risks: resizing/freeing while mmapped is prevented elsewhere, not here; overflow handling truncates writes and sets `COMEDI_CB_OVERFLOW`; non-DMA pages are marked `PageReserved`, so teardown correctness depends on `comedi_buf_map_kref_release()`.
- Study notes: understand the four count fields first (`buf_write_alloc_count`, `buf_write_count`, `buf_read_alloc_count`, `buf_read_count`); the code tracks reservation, publication, consumption, and wraparound separately.
