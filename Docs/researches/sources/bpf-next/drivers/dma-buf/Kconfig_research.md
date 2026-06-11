# Research: sources/bpf-next/drivers/dma-buf/Kconfig

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/Kconfig`
- Purpose: defines DMA-BUF framework feature toggles, test options, sync-file support, heaps, and `udmabuf`.
- Key symbols/config: `SYNC_FILE`, `SW_SYNC`, `UDMABUF`, `DMABUF_DEBUG`, `DMABUF_SELFTESTS`, `DMABUF_HEAPS`.
- Dependencies/integration: most options depend on `DMA_SHARED_BUFFER`; `SW_SYNC` additionally needs `DEBUG_FS`; `UDMABUF` needs `MEMFD_CREATE` or `COMPILE_TEST` and `MMU`. Heap suboptions are delegated to `drivers/dma-buf/heaps/Kconfig`.
- Risks/study notes: `DMABUF_DEBUG` defaults on under `DEBUG` and materially changes SG-table wrapping behavior in core code.
