# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_sh_mask.h

Source group: `group-001468-4c66133c0db4`
Grouped report: `Docs/researches/groups/group-001468-4c66133c0db4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_sh_mask.h`
- Purpose: field definitions for the DF 3.6 registers listed above.
- Important symbols: fabric access control fields mirror older DF; `DF_CS_UMC_AON0_DfGlobalCtrl` exposes three global hash interleave control bits for `64K`, `2M`, and `1G`; `DF_CS_UMC_AON0_DramBaseAddress0` defines DRAM aperture fields and includes both the standard `IntLvNumChan` mask and an `ALDEBARAN_*` variant; `DF_CS_UMC_AON0_DramLimitAddress0` encodes destination fabric ID, `AllowReqIO`, and limit address; both hardware assert mask registers define 32 one-bit masks each.
- Dependencies/integration: this is the semantic layer for DF 3.6 register programming. The Aldebaran-specific alternate mask is the most notable visible integration hook because it shows model-specific interpretation inside one DF generation family.
- Risks/study notes: the alternate `ALDEBARAN_DF_CS_UMC_AON0_DramBaseAddress0__IntLvNumChan_MASK` is a direct version/subtarget trap; using the generic mask on Aldebaran-class hardware would misdecode or misprogram channel interleave. The large hardware-assert bit tables are repetitive and easy to misuse without helper macros.
