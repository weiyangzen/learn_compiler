# Research: sources/bpf-next/drivers/dma-buf/Makefile

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/Makefile`
- Purpose: defines the DMA-BUF core, optional heap/sync drivers, and selftest objects.
- Key symbols/config: always builds `dma-buf.o`, `dma-fence*.o`, `dma-resv.o`, `dma-buf-mapping.o`; conditionally builds `dma-heap.o`, `heaps/`, `sync_file.o`, `sw_sync.o`, `udmabuf.o`, and `dmabuf_selftests.o`.
- Dependencies/integration: shows fence, reservation, and mapping helpers are core framework pieces; selftests aggregate `selftest.o` plus per-area tests.
- Risks/study notes: `dmabuf_selftests-y` names the exact test translation units covered by `CONFIG_DMABUF_SELFTESTS`.
