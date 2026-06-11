# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aldebaran_reg_init.c

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aldebaran_reg_init.c`
Purpose: initializes the `adev->reg_offset` table for Aldebaran IP blocks so soc15-style register access can resolve block/instance-relative MMIO offsets.

Important symbols/configuration:
- `aldebaran_reg_base_init(struct amdgpu_device *adev)`
- Iterates `i = 0 .. MAX_INSTANCE-1`
- Populates `reg_offset[...]` for `GC`, `HDP`, `MMHUB`, `ATHUB`, `NBIO`, `MP0`, `MP1`, `DF`, `OSSSYS`, `SDMA0..4`, `SMUIO`, `THM`, `UMC`, `VCN`
- Sources offsets from generated bases like `GC_BASE.instance[i]` in `aldebaran_ip_offset.h`

Dependencies/integration:
- Depends on `soc15.h`, `soc15_common.h`, and generated IP-offset data.
- Feeds the register accessor macros and helpers declared in `amdgpu.h`.

Risks:
- Comment says only needed blocks are initialized; any omitted block must never be accessed via this table.
- Casts generated base arrays to `uint32_t *`; this is table plumbing, but type safety is weak.
- `MAX_INSTANCE`/block-instance alignment must match the generated offset header.

Study notes:
- This is a standard ASIC bring-up file: no policy, mostly register-map wiring.
- Useful when tracing how `RREG32_SOC15`-style accessors find per-IP offsets.
