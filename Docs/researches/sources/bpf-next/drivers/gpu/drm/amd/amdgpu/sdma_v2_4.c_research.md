# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v2_4.c

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v2_4.c`
Purpose: full SDMA v2.4 IP block implementation for VI/Topaz-class hardware, including firmware loading, engine start/stop, ring ops, IB emission, VM PTE updates, IRQ handling, test paths, and buffer-copy/fill helpers.

Important symbols/configuration: firmware names are `topaz_sdma.bin` and `topaz_sdma1.bin`; `sdma_offsets[]` maps instance-local register spaces. Key subsystems are `sdma_v2_4_init_microcode()`, `sdma_v2_4_start()/gfx_resume()`, ring emit helpers (`emit_ib`, `emit_fence`, `emit_hdp_flush`, `emit_pipeline_sync`, `emit_vm_flush`, `emit_wreg`), VM PTE helpers (`copy_pte`, `write_pte`, `set_pte_pde`), and IRQ plumbing for trap/illegal-instruction events. The ring function table marks `secure_submission_supported = true`, uses 16-DW alignment, and supports burst NOPs when firmware feature version >= 20.

Dependencies/integration: integrates deeply with core AMDGPU abstractions: `amdgpu_ip_block_version`, `amdgpu_ring`, `amdgpu_ib`, `amdgpu_irq_src`, writeback slots, scheduler faulting, and VM/TLB helpers. It also programs “golden” register sequences for Topaz and exposes SDMA as the memory-manager buffer engine.

Risks/study notes: compute/RLC queue support is stubbed (`/* XXX todo */`), so this file is primarily the gfx SDMA path. There is heavy dependence on exact packet encodings from `iceland_sdma_pkt_open.h` and register-field macros; subtle off-by-one or endian issues would surface as DMA hangs or illegal-instruction interrupts.
