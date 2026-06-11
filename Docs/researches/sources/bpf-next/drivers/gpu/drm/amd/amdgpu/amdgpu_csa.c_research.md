# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_csa.c

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_csa.c`
Purpose: manages a static CSA buffer and VM mapping used for graphics preemption/context save support, especially in SR-IOV paths.

Important symbols/configuration:
- `amdgpu_csa_vaddr()` returns the reserved virtual address base using `AMDGPU_VA_RESERVED_CSA_START()` and sign extension.
- `amdgpu_allocate_static_csa()` allocates a kernel BO, zeroes it, and stores `adev->virt.csa_cpu_addr`.
- `amdgpu_map_static_csa()` / `amdgpu_unmap_static_csa()` lock the VM PD and BO with `drm_exec`, then add/remove VA mappings with RWX PTEs.

Dependencies:
- AMDGPU BO/kernel allocation and VM map/unmap APIs.
- `drm_exec` for ww-mutex style reservation.

Integration role:
- Supplies the per-device static CSA backing store that command submission later references through `fpriv->csa_va` and shadow/CSA metadata.

Risks:
- `amdgpu_allocate_static_csa()` ignores the return code from `amdgpu_bo_create_kernel()` and infers failure from `*bo`; callers should assume the BO pointer is the real success signal.
- Mapping uses executable PTEs; changes here affect preemption and metadata ABI expectations.

Study notes:
- Small file; the main thing to understand is how it hands a reserved VA/BO pair to VM code.
