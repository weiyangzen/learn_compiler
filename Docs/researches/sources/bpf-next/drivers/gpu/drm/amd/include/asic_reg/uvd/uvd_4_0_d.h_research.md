# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_0_d.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_0_d.h`
- Purpose: UVD 4.0 register address header, largely the same functional surface as 3.1 but reformatted and with a few naming/address deltas.
- Important symbols: same core groups remain present, including `mmUVD_CGC_*`, `mmUVD_LMI_*`, `mmUVD_RBC_*`, `mmUVD_VCPU_*`, `mmUVD_SEMA_*`, plus `ixUVD_*` indexed registers and `mmUVD_GP_SCRATCH4`.
- Dependencies/integration: pairs with `uvd_4_0_sh_mask.h`; the consumer side likely switches headers by ASIC family while reusing broadly similar programming sequences.
- Risks: some register addresses differ from 3.1, and at least one visible naming anomaly exists: `mmUVD_VCPU_CACHE_OFFSET1` shares `0x3D38` with `mmUVD_GP_SCRATCH4` in this header, so callers need external validation rather than assuming uniqueness from names alone.
- Study notes: compared with 3.1, this header looks like a generation refresh rather than a redesign; studying deltas against 3.1/4.2 is useful for spotting stable versus moving register interfaces.
