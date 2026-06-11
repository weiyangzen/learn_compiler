# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.h`
Purpose: defines SDMA instance state, IRQ indices, RAS wrappers, reset hooks, and the generic buffer-copy/fill function interface. Important symbols are `AMDGPU_MAX_SDMA_INSTANCES`, `enum amdgpu_sdma_irq`, `struct amdgpu_sdma_funcs`, `struct amdgpu_sdma_instance`, `struct amdgpu_sdma`, `struct amdgpu_buffer_funcs`, and the public helper prototypes. Integration role: this header is the shared schema for SDMA firmware/rings/reset/RAS state embedded in `struct amdgpu_device`. Study note: the instance struct couples firmware metadata, two rings (`ring` and optional `page`), reset mutex, guilt tracking, and per-instance function hooks, which explains the breadth of the `.c` file.
