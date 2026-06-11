# Research: sources/bpf-next/drivers/misc/ocxl/context.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/ocxl/context.c`
- Purpose: lifecycle and MMU-facing state for one OCXL AFU context/PASID.
- Important symbols: `ocxl_context_alloc()/free()`, `ocxl_context_attach()/detach()`, mmap fault handlers for per-process MMIO and AFU IRQ trigger pages, XSL fault callback `xsl_fault_error()`.
- Dependencies: scheduler/mm structures, OCXL link APIs, config helpers, tracing, internal context/AFU types.
- Integration role: allocates PASIDs from the AFU, attaches them to platform link process elements, exposes per-context MMIO and interrupt trigger mappings to userspace, and records translation fault events for later delivery through `file.c`.
- Mapping behavior: offsets below `irq_base_offset` map per-process MMIO; offsets above map a single AFU IRQ trigger page; all mappings are noncached `VM_IO | VM_PFNMAP`.
- Risks: detach returning `-EBUSY` after PASID termination timeout intentionally leaks the context to avoid tearing down a still-usable PE; mmap validity depends on current attach state; mapping invalidation on force detach uses `unmap_mapping_range()`.
- Study notes: the status machine here is small (`OPENED`, `ATTACHED`, `CLOSED` implied by code) but critical for ioctl/mmap/release behavior in `file.c`.
