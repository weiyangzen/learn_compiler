# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_doorbell_mgr.c

Source group: `group-001323-0134e17218b1`
Grouped report: `Docs/researches/groups/group-001323-0134e17218b1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_doorbell_mgr.c`
- Purpose: implements low-level doorbell accessors plus kernel doorbell BAR setup/allocation.
- Important symbols/config: `amdgpu_mm_rdoorbell`, `amdgpu_mm_wdoorbell`, `amdgpu_mm_rdoorbell64`, `amdgpu_mm_wdoorbell64`; `amdgpu_doorbell_index_on_bar`; `amdgpu_doorbell_create_kernel_doorbells`; `amdgpu_doorbell_init`; `amdgpu_doorbell_fini`.
- Dependencies: `adev->doorbell` state, `amdgpu_device_skip_hw_access()`, PCI BAR 2 resource info, `amdgpu_asic_init_doorbell_index()`, BO kernel allocation helper `amdgpu_bo_create_kernel()`, and MES state (`adev->mes.db_start_dw_offset`).
- Integration role: this is the executable half of the doorbell subsystem. It validates aperture bounds, maps kernel-visible doorbell memory, reserves space for the graphics driver and MES test usage, and exposes a uniform API for 32-bit/64-bit doorbell MMIO.
- Risks: bounds checking only logs on overflow; callers still get no hardware action. `amdgpu_mm_rdoorbell64`/`wdoorbell64` cast `cpu_addr + index` to `atomic64_t *`, so correctness depends on the index convention matching qword layout expectations. `amdgpu_doorbell_init()` adds an extra page for Vega+ paging queues, so consumers must not assume `max_assignment + 1` is the whole mapped range.
- Study notes: pair this with `amdgpu_doorbell.h`: the header gives the index layouts, this file shows how those indices are turned into mapped BAR accesses and kernel allocations.
