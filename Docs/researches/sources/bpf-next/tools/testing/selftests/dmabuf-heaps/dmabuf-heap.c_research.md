# Research: sources/bpf-next/tools/testing/selftests/dmabuf-heaps/dmabuf-heap.c

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/dmabuf-heaps/dmabuf-heap.c`
Purpose: validate dma-heap allocation, mmap/write/sync behavior, importer interop via vgem/DRM PRIME, zeroing guarantees, ioctl forward/backward-compatibility, and expected error handling for every heap in `/dev/dma_heap`. Important helpers are `dmabuf_heap_alloc*()`, `dmabuf_sync()`, vgem helpers (`open_vgem`, `import_vgem_fd`, `close_handle`), and test entrypoints `test_alloc_and_import`, `test_alloc_zeroed`, `test_alloc_compat`, `test_alloc_errors`; plan size is `11 * numer_of_heaps()`. Risk/study note: success path in `test_alloc_and_import()` returns before closing/unmapping several resources, and `numer_of_heaps()` never closes the directory stream.
