# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_1_sh_mask.h

Source group: `group-001557-a899aa19abef`
Grouped report: `Docs/researches/groups/group-001557-a899aa19abef_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_1_sh_mask.h`
- Purpose: bitfield map for UMC 6.1.1 ECC telemetry and MCA state.
- Important symbols/configuration: `EccErrCntSel` has chip-select selection, interrupt selection, and enable; `EccErrCnt` exposes a 16-bit count; `MCUMC_STATUST0` is a 64-bit MCA status with error code/ext, core id, scrub/poison/deferred/UECC/CECC, transparency/syndrome/TCC, and final validity/severity bits; `MCUMC_ADDRT0` splits a 56-bit address plus explicit `LSB` and reserved bits.
- Dependencies: relies on the offset header and 64-bit register access paths.
- Integration role: supports both live ECC statistics and detailed fault decoding for memory errors.
- Risks: MCA status has many reserved ranges; misinterpreting `AddrV`, `MiscV`, `UC`, or `Val` can produce bad diagnostics; `LSB` lives in the address register here, unlike the 12.0.0 layout where `AddrLsb` is in `STATUST0`.
- Study notes: the status/address layout difference versus 12.0.0 is the main generation-specific detail to remember.
