# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cyan_skillfish_reg_init.c

Source group: `group-001335-864454a18fea`
Grouped report: `Docs/researches/groups/group-001335-864454a18fea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cyan_skillfish_reg_init.c`
- Purpose: initializes the `adev->reg_offset` table for the Cyan Skillfish platform and sets `adev->gfx.xcc_mask`.
- Important symbols/config: the only function is `cyan_skillfish_reg_base_init(struct amdgpu_device *adev)`. It sets `adev->gfx.xcc_mask = 1`, then loops over `i < MAX_INSTANCE` and assigns per-HWIP base pointers from generated offset tables such as `GC_BASE.instance[i]`, `HDP_BASE.instance[i]`, `MMHUB_BASE.instance[i]`, `NBIO_BASE.instance[i]`, `UVD0_BASE.instance[i]`, `DMU_BASE.instance[i]`, and others.
- Dependencies: includes `amdgpu.h`, `nv.h`, `soc15_common.h`, `soc15_hw_ip.h`, and `cyan_skillfish_ip_offset.h`. It depends on HWIP enums like `GC_HWIP`, `VCN_HWIP`, `DCE_HWIP`, and macros/data objects like `GC_BASE`.
- Integration role: this is platform bring-up glue. Later MMIO helpers can index `adev->reg_offset[hwip][instance]` only after this mapping is installed.
- Risks: the mapping is intentionally incomplete per the comment (“only initialized the blocke needed by driver”), so callers must not assume every IP block is valid. Several entries are aliases rather than dedicated blocks (`SDMA0_HWIP` and `SDMA1_HWIP` both point to `GC_BASE`; `DCE_HWIP` uses `DMU_BASE`; `VCN_HWIP` uses `UVD0_BASE`), which makes wrong-base bugs hard to spot.
- Study notes: there is no validation, no feature probing, and no error path. This is a deterministic table fill for a very specific ASIC family.
