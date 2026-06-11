# Research: sources/bpf-next/include/xen/xen-front-pgdir-shbuf.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/xen-front-pgdir-shbuf.h`
- Purpose: frontend helper API for Xen shared buffers described by a grant-backed page directory.
- Important symbols: `struct xen_front_pgdir_shbuf`, config struct `xen_front_pgdir_shbuf_cfg`, lifecycle functions `alloc/get_dir_start/map/unmap/free`, internal mode switch `be_alloc`, and backend map handles.
- Dependencies/integration: depends on Linux kernel types, Xen grant-table types, and `struct xenbus_device`; intended for frontend/backend shared-memory protocols that need directory pages plus payload pages.
- Risks: semantics differ depending on whether backend allocates the buffer (`be_alloc`); `num_grefs` counts different things in each mode. Consumers must pair map/unmap and free correctly.
- Study notes: comments are unusually clear about ownership and grant-reference counting; follow them literally.
