# Research: sources/bpf-next/drivers/infiniband/core/umem_dmabuf.c

Source group: `group-001969-ae5f745e3ce9`
Grouped report: `Docs/researches/groups/group-001969-ae5f745e3ce9_research.md`

## `sources/bpf-next/drivers/infiniband/core/umem_dmabuf.c`
Purpose: `ib_umem` implementation backed by `dma-buf`, including attachment, pinning, SG trimming to requested offset/length, revocation, and reservation-lock coordination.

Important symbols/configuration:
- `ib_umem_dmabuf_map_pages()` / `ib_umem_dmabuf_unmap_pages()`: map an attachment, trim first/last SG entries in place to the requested range, wait on exporter fences, then restore on unmap.
- `ib_umem_dmabuf_get_with_dma_device()`: common attach/setup path.
- `ib_umem_dmabuf_get_pinned_*()` variants: pin exporter pages and optionally return with `dma_resv_lock` held.
- `ib_umem_dmabuf_attach_pinned_ops` and `_revocable_ops`: attach policy, including `invalidate_mappings` callback for revocable mappings.
- `ib_umem_dmabuf_revoke_locked()` / `ib_umem_dmabuf_revoke()` / `ib_umem_dmabuf_release()`: tear down mapping, unpin, mark revoked, and invoke driver callback once.

Dependencies:
- DMA-BUF core: `dma_buf_get/put`, `dma_buf_dynamic_attach`, `dma_buf_map_attachment`, `dma_buf_pin`, `dma_resv_*`.
- `uverbs.h` for `struct ib_umem_dmabuf` definition and generic release dispatch via `ib_umem_release()`.

Integration role:
- Allows RDMA registrations to target externally owned shared DMA memory instead of pinned anonymous/file-backed user pages.
- Revocable path is specifically for devices/drivers that can react to exporter invalidation without use-after-free.

Risks:
- SG trimming mutates exporter-provided SG entries in place; restore logic must always run or later users observe corrupted lengths/addresses.
- Callers must obey the reservation-lock protocol exactly, especially for revocable mappings where the callback can race with driver use.
- `revoked` state converts future map/access to failure; upper layers must propagate that into MR fault/error behavior.

Study notes:
- The locking contract is part of the API, not an implementation detail. The comments around `ib_umem_dmabuf_get_pinned_revocable_and_lock()` are the key behavioral spec.
- `nmap`, `first_sg_offset`, and `last_sg_trim` are the fields to track when debugging partial-range mappings.
