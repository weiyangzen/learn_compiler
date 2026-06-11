# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/mock_dmabuf.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/mock_dmabuf.c`
Purpose: in-memory mock dma-buf exporter used by dma-buf selftests.
Key symbols: `mock_map_dma_buf()` builds and DMA-maps an `sg_table`; `mock_dmabuf_vmap/vunmap()` map pages with `vm_map_ram`; `mock_dmabuf_release()` drops held pages; internal `mock_dmabuf()` allocates pages and exports a dma-buf.
Dependencies/integration: implements `dma_buf_ops` sufficient for map/unmap/vmap/vunmap testing.
Risks/study notes: `.mmap` deliberately returns `-ENODEV`; the exported object is page-backed only and does not simulate more exotic importer/exporter behavior; DMA mapping failures unwind through sg-table cleanup paths that selftests implicitly exercise.
