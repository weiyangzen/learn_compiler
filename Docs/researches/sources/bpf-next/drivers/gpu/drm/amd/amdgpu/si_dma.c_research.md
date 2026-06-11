# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_dma.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_dma.c`
Purpose: implements SI SDMA engines: ring management, IB submission, fences, VM PTE/PDE updates, copy/fill buffer helpers, IRQ handling, idle/wait hooks, and SDMA IP-block lifecycle.  
Important symbols/configuration: `sdma_offsets[]`, ring ops in `si_dma_ring_funcs`, VM helpers (`si_dma_vm_copy_pte`, `si_dma_vm_write_pte`, `si_dma_vm_set_pte_pde`), IP hooks in `si_dma_ip_funcs`, and buffer ops in `si_dma_buffer_funcs`; ring sizing is fixed at 1024 dwords in `amdgpu_ring_init()`.  
Dependencies/integration role: plugs into the amdgpu IP framework as `si_dma_ip_block`, uses fence/IB/WB/IRQ helpers from core amdgpu, and relies on `sid.h` packet encodings plus OSS register definitions for DMA control.  
Risks/study notes: packet encoding is very hardware-specific and alignment-sensitive (`emit_ib` pads to an 8-DW boundary); `soft_reset` is stubbed, power/clock gating writes are blunt register toggles, and the code assumes exactly two SDMA instances via `SDMA_MAX_INSTANCE`.
