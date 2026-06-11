# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_10_0_sh_mask.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_10_0_sh_mask.h`
- Purpose: bitfield definitions for the UMC 8.10.0 registers declared in the sibling offset header.
- Important symbols/configuration: GECC counter-selection bits (`GeccErrInt`, `GeccErrCntEn`, `PoisonCntEn`), split counter fields in `UMCCH0_0_GeccErrCnt`, full MCA status decomposition in `MCA_UMC_UMC0_MCUMC_STATUST0`, address extraction in `MCA_UMC_UMC0_MCUMC_ADDRT0`, and fatal-enable control in `UMCCH0_0_GeccCtrl__UCFatalEn`.
- Dependencies/integration: depends on callers pairing the right offset macro with the right shift/mask macro; the long `STATUST0` layout is clearly meant for error decode/reporting logic rather than raw register access alone.
- Risks: many reserved fields are named but not documented here, so writes must preserve unknown bits; the 64-bit MCA masks use `L` suffixes, so consumer code needs the right integer width to avoid truncation on narrow builds.
- Study notes: `STATUST0` exposes software-relevant syndrome/validity/error-class bits (`UECC`, `CECC`, `Overflow`, `Val`, `AddrV`, `MiscV`), which is the key surface for diagnosing corrected vs uncorrected UMC events.
