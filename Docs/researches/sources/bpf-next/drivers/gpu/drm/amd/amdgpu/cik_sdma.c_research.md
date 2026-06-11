# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_sdma.c

Source group: `group-001334-3942479ac4b8`
Grouped report: `Docs/researches/groups/group-001334-3942479ac4b8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_sdma.c`
- Purpose: CIK System DMA engine implementation covering firmware loading, ring setup, IB submission, fences, VM PTE updates, buffer copy/fill helpers, IRQ processing, clock-gating hooks, and IP block lifecycle.
- Important symbols/configuration: `sdma_offsets[]` maps instance 0/1 register windows; `MODULE_FIRMWARE(...)` declares required microcode blobs; `cik_sdma_init_microcode` selects filenames by `asic_type`; `cik_sdma_ring_funcs` defines packet emission sizes and entry points; `cik_sdma_vm_pte_funcs` provides VM update emitters; `cik_sdma_trap_irq_funcs` and `cik_sdma_illegal_inst_irq_funcs` bind IRQ handling; `cik_ctx_switch_enable` optionally programs `amdgpu_sdma_phase_quantum`.
- Dependencies: relies on firmware headers, AMDGPU ring/IB/fence/VM infrastructure, SRBM selection from `cik.c`, packet/register macros from `cikd.h` and generated register headers, and IRQ infrastructure.
- Integration role: this is the DMA execution backend for buffer moves, VM updates, and one or two user-visible SDMA rings. It also becomes `adev->mman.buffer_funcs` and the VM PTE scheduler backend.
- Risks: compute/RLC queue support is stubbed (`cik_sdma_rlc_stop/resume` are TODO), so only gfx-ring functionality is present here; firmware absence is fatal; ring/IB packet alignment rules are strict (`8 DW` boundaries, explicit NOP padding); illegal instruction IRQ escalates to `drm_sched_fault`, so malformed command streams will fault the scheduler.
- Study notes: useful reading order is firmware load/startup, ring emit primitives, test paths, VM emitters, then IRQ. The `emit_frame_size` calculation in `cik_sdma_ring_funcs` is an important contract with generic ring allocation logic.
