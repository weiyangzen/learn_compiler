# Research: sources/bpf-next/drivers/gpu/drm/radeon/si_dma.c

Source group: `group-001796-4993da402cbd`
Grouped report: `Docs/researches/groups/group-001796-4993da402cbd_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/si_dma.c`
Purpose: SI-specific DMA engine helpers, mainly for VM page-table updates, DMA-based copies, and DMA lockup detection.

Important symbols/configuration:
- `si_dma_is_lockup()` maps a ring index to `RADEON_RESET_DMA` or `RADEON_RESET_DMA1` using `si_gpu_check_soft_reset()`.
- VM update helpers build DMA IB packets directly:
  - `si_dma_vm_copy_pages()` copies PTEs from a source buffer.
  - `si_dma_vm_write_pages()` writes per-entry values, handling system pages through `radeon_vm_map_gart()`.
  - `si_dma_vm_set_pages()` emits physically contiguous VRAM-oriented PTE/PDE programming packets.
  - All three chunk work to hardware limits (`0xFFFF8`, `0xFFFFE`).
- `si_dma_vm_flush()` invalidates a VM context by SRBM writes through the DMA ring, then polls `VM_INVALIDATE_REQUEST`.
- `si_copy_dma()` is the high-level BO/page mover:
  - acquires a DMA ring,
  - syncs against a reservation object,
  - emits one or more `DMA_PACKET_COPY` commands,
  - emits a fence and commits.

Dependencies/integration role:
- Includes `radeon.h`, `radeon_asic.h`, `radeon_trace.h`, `si.h`, `sid.h`.
- Depends on generic ring/fence/sync/VM helpers from Radeon core; this file only supplies SI packet encodings and sequencing.
- Complements `si.c`: `si.c` brings DMA rings up and routes IRQ/reset handling, while `si_dma.c` provides operational DMA workloads.

Risks:
- Page-table writers assume callers pass correct `flags`, alignment, and address class; misuse can corrupt VM mappings.
- Chunking limits are hardware-specific and manually encoded; off-by-one errors here would damage IB formation.
- `si_dma_vm_flush()` only writes VM invalidation registers and polls; ordering with other engines depends on broader ring/fence discipline outside this file.

Study notes:
- Best read alongside the VM code in `si.c`: `si_vm_flush()` shows the PM4 path, while this file shows the SDMA path for the same conceptual operation.
- `si_copy_dma()` is the clearest end-to-end example of how the SI DMA ring is used in normal buffer movement.
