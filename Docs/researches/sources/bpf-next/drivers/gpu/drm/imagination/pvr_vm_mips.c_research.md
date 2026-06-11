# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_vm_mips.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_vm_mips.c`
- Purpose: MIPS-specific firmware page-table allocation and mapping layer for firmware objects.
- Important symbols: `pvr_vm_mips_init()`, `pvr_vm_mips_fini()`, `pvr_vm_mips_map()`, `pvr_vm_mips_unmap()`, `get_mips_pte_flags()`.
- Dependencies: MIPS layout macros from `pvr_rogue_mips.h`, firmware-device/object state from `pvr_fw_mips.h`/`pvr_device.h`, DMA mapping, MMU flush helpers.
- Integration role: builds a host-managed page-table image for the MIPS firmware core and updates PTEs when firmware objects are allocated/freed in the firmware heap.
- Risks: page-table size is capped at 4 host 4K pages; mapping assumes firmware objects are 4K-aligned and entirely inside the firmware heap; any partial failure forces manual zeroing and MMU flush.
- Study notes: bus width selects both PFN mask and cache policy; PTEs are written with `WRITE_ONCE()` and followed by global MMU flush requests.
