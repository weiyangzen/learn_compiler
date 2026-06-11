# Research: sources/bpf-next/include/linux/virtio_dma_buf.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/virtio_dma_buf.h`
Purpose: dma-buf export/attach helpers for virtio-exported objects. Important symbols: `virtio_dma_buf_ops`, `virtio_dma_buf_attach()`, export helper, type test, UUID fetch. Dependencies: dma-buf, UUID, virtio. Integration role: standardizes how virtio-backed shared objects become dma-bufs with UUID discoverability and virtio-specific attach behavior. Risks: custom exporters must set `ops.attach` to `virtio_dma_buf_attach`; `get_uuid` is required for UUID-based interoperability. Study notes: this is an adapter layer on top of normal `dma_buf_ops`, not a separate buffer model.
