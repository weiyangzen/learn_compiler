# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_prime.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_prime.c`
- Minimal PRIME hooks, mostly intentionally unsupported because QXL is treated as a self-contained virtual GPU.
- `qxl_gem_prime_pin()/unpin()` delegate to BO pin helpers; SG-table export/import return `-ENOSYS`; vmap/vunmap wrap BO mapping helpers.
- Dependencies: GEM/PRIME interfaces and BO helpers.
- Integration role: satisfies DRM driver hooks without enabling real cross-device dma-buf sharing.
- Risk/study note: comments explicitly state the design assumption that no other driver should share buffers with QXL.
