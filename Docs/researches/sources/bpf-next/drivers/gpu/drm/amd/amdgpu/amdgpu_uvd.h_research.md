# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_uvd.h

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_uvd.h`
- Purpose: declares UVD constants, per-instance/per-device state, and exported control/test/parser entrypoints.
- Important symbols: memory sizing macros (`STACK/HEAP/SESSION/FIRMWARE_OFFSET`), `struct amdgpu_uvd_inst` for per-engine BO/ring/IRQ state, and `struct amdgpu_uvd` for firmware metadata, handle tracking, scheduler entity, idle work, and instance array.
- Dependency surface: uses `common_firmware_header`, `amdgpu_bo`, `amdgpu_ring`, `drm_file`, `dma_fence`, and atomic handle accounting.
- Integration role: shared state definition for UVD initialization, suspend/resume, job submission tests, and per-file handle cleanup.
- Risks: fixed-size arrays (`AMDGPU_MAX_UVD_HANDLES`, `AMDGPU_MAX_UVD_INSTANCES`) make bounds and harvesting configuration correctness important; firmware-size macro reads firmware header fields directly.
- Study notes: compare to `amdgpu_vce.h` and `amdgpu_vcn.h` to see the evolution from fixed per-block handle arrays toward more instance-centric and firmware-shared designs.
