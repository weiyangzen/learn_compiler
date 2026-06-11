# Research: sources/bpf-next/drivers/gpu/drm/radeon/smu7_fusion.h

Source group: `group-001798-459c34d4996e`
Grouped report: `Docs/researches/groups/group-001798-459c34d4996e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/smu7_fusion.h`
- Purpose: packed SMU7 DPM ABI for fusion/APU parts, with a different resource model from discrete GPUs.
- Important symbols: fusion `SMU7_SoftRegisters`; `SMU7_Fusion_GraphicsLevel`, `GIOLevel`, `UvdLevel`, `ExtClkLevel`, `ACPILevel`, `NbDpm`; master tables `SMU7_Fusion_DpmTable` and `SMU7_Fusion_GIODpmTable`.
- Dependencies: includes `smu7.h`; depends on `SMU__NUM_SCLK_DPM_STATE` and shared SMU7 max-level constants.
- Integration role: firmware-facing description of graphics/GIO/UVD/VCE/ACP/SAMU DPM behavior for integrated platforms, including DRAM logging and NB power-state interactions.
- Risks: this header defines `struct SMU7_SoftRegisters` with the same name used in `smu7_discrete.h`, so including both in one TU would conflict; packed layout again makes version skew dangerous.
- Study notes: compared with discrete, fusion shifts emphasis from separate VDDC/VDDCI/MVDD tables to NB/GIO coordination and simpler voltage descriptors.
