# Research: sources/bpf-next/drivers/xen/xen-front-pgdir-shbuf.c

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/xen-front-pgdir-shbuf.c`
- Purpose: helper library for Xen frontend/backend shared buffers that are described by page-directory pages containing grant references.
- Important symbols/configuration: `struct xen_page_directory` defines the on-wire directory page format; `struct xen_front_pgdir_shbuf_ops` abstracts backend-allocated vs frontend-allocated buffer behavior; exported helpers include `*_alloc`, `*_map`, `*_unmap`, `*_free`, and `*_get_dir_start`.
- Dependencies/integration: depends on grant-table APIs, XenBus peer IDs, optional backend-provided grefs, and external `struct xen_front_pgdir_shbuf` definitions from the included public header.
- Risks: ownership mode matters a lot. In backend-allocated mode only directory pages are granted locally and the actual buffer pages are mapped from backend-provided grefs; in local mode the frontend grants both directory and data pages. Partial failures must correctly revoke grant refs and unmap only successfully mapped pages.
- Study notes: `xen_front_pgdir_shbuf_alloc()` selects `backend_ops` or `local_ops`, computes `num_grefs`, allocates storage, grants refs, and fills the directory. `backend_map()`/`backend_unmap()` are the core mechanics for externally allocated buffers.
