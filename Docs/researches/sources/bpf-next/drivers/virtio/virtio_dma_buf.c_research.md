# Research: sources/bpf-next/drivers/virtio/virtio_dma_buf.c

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virtio/virtio_dma_buf.c`
- Purpose: helper layer for dma-bufs exported by virtio drivers, with UUID-aware validation/access.
- Important symbols: `virtio_dma_buf_export`, `virtio_dma_buf_attach`, `is_virtio_dma_buf`, `virtio_dma_buf_get_uuid`.
- Dependencies: generic dma-buf API and `struct virtio_dma_buf_ops` contract from `linux/virtio_dma_buf.h`.
- Integration role: standardizes how virtio exporters expose dma-bufs so other virtio consumers can detect them and query a stable UUID.
- Risks: validation is signature-based (`attach == virtio_dma_buf_attach`), so misuse of ops wiring will make an exporter invisible or invalid; wrapper only checks minimal invariants.
- Study notes: `virtio_dma_buf_export()` requires `exp_info->ops` to be the embedded `ops` inside a `virtio_dma_buf_ops`, and requires a `get_uuid` implementation.
