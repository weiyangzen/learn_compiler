# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_6_0_d.h

Source group: `group-001559-e3d633dca0ae`
Grouped report: `Docs/researches/groups/group-001559-e3d633dca0ae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_6_0_d.h`
Purpose: register address definitions for UVD 6.0. `mm*` names are memory-mapped register offsets; `ix*` names are indexed register selectors.

Important symbols/configuration:
- Front-door control/message registers: `mmUVD_SEMA_*`, `mmUVD_GPCOM_VCPU_*`, `mmUVD_ENGINE_CNTL`.
- Decode/ring control: `mmUVD_RB_*`, `mmUVD_RBC_*`, `mmUVD_STATUS`, `mmUVD_CONTEXT_ID`.
- Memory/power/clocking: `mmUVD_LMI_*`, `mmUVD_CGC_*`, `mmUVD_SOFT_RESET`, `mmUVD_POWER_STATUS`, `mmUVD_POWER_STATUS_U`.
- Indexed internal config: `ixUVD_LMI_VMID_INTERNAL*`, `ixUVD_LMI_CACHE_CTRL`, `ixUVD_CGC_MEM_CTRL`, `ixUVD_CGC_CTRL2`.
- Power-gating FSM and tiling config: `mmUVD_PGFSM_*`, `mmUVD_MIF_*_ADDR_CONFIG`, `mmUVD_JPEG_ADDR_CONFIG`.

Dependencies:
- Meant to pair with `uvd_6_0_sh_mask.h` for field packing and with `uvd_6_0_enum.h` for symbolic field values.
- No logic; it is consumed by low-level driver MMIO code.

Integration role:
- Defines the stable numeric register map for all UVD 6.0 programming sequences.
- `mm` vs `ix` split matters: some state is directly addressed, some is accessed through indexed mechanisms.

Risks:
- Offset mistakes are catastrophic because all access is raw MMIO/indexed I/O.
- Similar register names across generations can hide subtle relocation differences.
- Mixed direct/indexed registers increase caller complexity.

Study notes:
- Good anchor file for tracing any UVD 6.0 register write sequence.
- Groupings in the file reflect hardware domains: message path, ring buffers, LMI, CGC, SUVD, PGFSM, address config.
