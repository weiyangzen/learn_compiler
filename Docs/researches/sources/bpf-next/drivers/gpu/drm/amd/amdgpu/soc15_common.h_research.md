# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15_common.h

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15_common.h`
- Purpose: core register access macro layer for soc15-style IP blocks, including normal MMIO, RLC-mediated access, SR-IOV indirection, offset helpers, and SMN/ext addressing.
- Important symbols/configuration: `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_RLC`, `WREG32_SOC15_RLC_SHADOW`, `RREG32_SOC15_EXT`, `WREG32_SOC15_EXT`, `GET_INST`, `GET_MASK`.
- Dependencies: relies on `adev->reg_offset`, `adev->ip_map`, SR-IOV helpers like `amdgpu_sriov_rreg/wreg`, and PCIe-ext accessors. Generated register headers provide the `*_BASE_IDX` and register tokens these macros consume.
- Integration role: this header is the ABI glue that makes all later SoC files mostly register-name based instead of raw-address based.
- Risks: macros are side-effect-heavy and assume a specific lexical environment; debugging bad accesses is difficult. The RLC/SR-IOV conditional paths mean the same call site may hit different transport mechanisms depending on runtime virtualization state.
- Study notes: distinguish raw `RREG32/WREG32` from `*_SOC15*` helpers; the latter are what preserve IP-instance/segment abstraction and virtualization behavior.
