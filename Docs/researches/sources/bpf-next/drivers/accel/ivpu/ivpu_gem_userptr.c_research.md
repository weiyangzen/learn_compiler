# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_gem_userptr.c

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_gem_userptr.c`
- Purpose: create IVPU BOs backed by pinned userspace pages via an internal exported dma-buf.
- Important symbols: custom `dma_buf_ops`, `ivpu_create_userptr_dmabuf()`, `ivpu_bo_create_from_userptr()`, `ivpu_bo_create_from_userptr_ioctl()`.
- Dependencies/integration: uses `pin_user_pages_fast`, sg-table construction, dma-buf export/import, then reuses the normal GEM prime import path.
- Risks/study notes: long-term pinning (`FOLL_LONGTERM`) is high impact. No capability gate is visible in this file despite including `<linux/capability.h>`. Correctness depends on page-aligned user pointers/sizes and the imported BO open path assigning a VPU address later.
