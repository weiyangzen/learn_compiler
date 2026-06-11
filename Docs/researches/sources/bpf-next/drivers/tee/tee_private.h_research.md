# Research: sources/bpf-next/drivers/tee/tee_private.h

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/tee/tee_private.h`
- Purpose: small internal header for shared-memory internals not exposed in the public TEE API.
- Important symbols: `struct tee_shm_dmabuf_ref`, `tee_shm_get_fd()`, `tee_shm_alloc_user_buf()`, `tee_shm_register_user_buf()`, `tee_heap_update_from_dma_buf()`.
- Dependencies/integration: included by core SHM/pool/heap implementations; the `tee_shm_dmabuf_ref` wrapper is the private shape used when a `tee_shm` represents a registered DMA-BUF fd.
- Risks/study notes: this file is intentionally minimal, so most behavior is defined by its consumers; changes here ripple into both generic TEE SHM code and protected-memory heap support.
