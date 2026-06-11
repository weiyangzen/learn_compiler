# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umr.h

Source group: `group-001330-8827ecde63c3`
Grouped report: `Docs/researches/groups/group-001330-8827ecde63c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umr.h`
- Purpose: ioctl/data definitions for AMDGPU debugfs register and wave/GPR inspection interfaces.
- Important symbols: `struct amdgpu_debugfs_regs2_iocdata`, `_v2`, and `struct amdgpu_debugfs_gprwave_iocdata`; per-open state structs `amdgpu_debugfs_regs2_data` / `...gprwave_data`; ioctl command enums and `_IOWR` definitions.
- ABI relevance: these structs and ioctl numbers are the binary interface for user space tooling talking to the debugfs MMIO inspection endpoints. `v2` extends register-state selection with `xcc_id`.
- Dependencies: Linux ioctl encoding and an external `struct amdgpu_device` declaration from the including translation unit.
- Integration role: pure interface header consumed by debugfs implementation elsewhere; it packages GRBM/SRBM selectors, queue/wave selectors, and per-file state.
- Risks: debugfs ioctls are not stable UAPI in the same way as DRM ioctls, but they are still binary interfaces for tooling. Structure layout changes must preserve command compatibility if old tooling is expected to keep working.
- Study notes: this file contains no logic; its value is in documenting the selector knobs exposed by the debug register/wave readers.
