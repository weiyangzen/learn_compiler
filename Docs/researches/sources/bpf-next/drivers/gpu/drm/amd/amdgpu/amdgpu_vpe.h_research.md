# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vpe.h

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vpe.h`
- Purpose: interface/header for the VPE block.
- Important symbols/config: `AMDGPU_MAX_VPE_INSTANCES`, `struct vpe_funcs` virtualizes ASIC-specific hooks, `struct vpe_regs` names register slots the generic code uses, `struct amdgpu_vpe` stores ring/IRQ/fw/cmdbuf/work/DPM state, and helper macros dispatch through `vpe->funcs`.
- Dependencies: AMDGPU ring/IRQ types and `vpe_6_1_fw_if.h`.
- Integration role: lets generic VPE code in `amdgpu_vpe.c` call family-specific register layout and microcode/ring operations without hardcoding per-IP details everywhere.
- Risks: the macro-heavy dispatch style hides missing-function cases by returning `0`, which simplifies call sites but can also mask incomplete backends if not validated by init logic.
- Study notes: use this alongside `amdgpu_vpe.c`: the header defines the abstraction boundary, while the `.c` file fills in common policy and one IP block version.
