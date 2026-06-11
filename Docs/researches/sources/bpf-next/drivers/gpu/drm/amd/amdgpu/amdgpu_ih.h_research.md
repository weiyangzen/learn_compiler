# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ih.h

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ih.h`
- Purpose: IH ring data structures, helper macros, and function declarations.
- Important symbols/configuration: ring-size constants, `struct amdgpu_ih_regs`, `struct amdgpu_ih_ring`, timestamp wrap helpers, `struct amdgpu_ih_funcs`, and accessor macros like `amdgpu_ih_get_wptr`.
- Dependencies: consumed by IRQ code and ASIC-specific IH implementations.
- Integration role: defines the generic IH ABI between common code and per-ASIC register programming/IV decode logic.
- Risks: the `amdgpu_ih_decode_iv` macro as shown references `ih` without taking it as a parameter, which looks error-prone or unused; timestamp comparisons rely on a 48-bit wrap convention and must match hardware encoding.
- Study notes: `processed_timestamp`, `wait_process`, and `overflow` are the fields that matter for higher-level synchronization and recovery, not just interrupt dispatch.
