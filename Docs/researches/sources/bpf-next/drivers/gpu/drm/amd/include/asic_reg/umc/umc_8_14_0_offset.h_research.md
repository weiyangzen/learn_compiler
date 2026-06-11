# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_14_0_offset.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_14_0_offset.h`
- Purpose: minimal UMC 8.14.0 offset map containing only GECC error count selection and count registers.
- Important symbols: `regUMCCH0_GeccErrCntSel`, `regUMCCH0_GeccErrCnt`, both with `*_BASE_IDX` set to `0`.
- Dependencies/integration: pairs with `umc_8_14_0_sh_mask.h`; unlike 8.10.0, this header does not expose MCA status/address or GECC control definitions, so any code using this variant can only rely on the two counter registers visible here.
- Risks: the symbol names dropped the `_0` channel suffix used in older versions, so cross-version generic code must not assume a shared spelling pattern; reduced surface area also means feature parity cannot be assumed.
- Study notes: this looks like a narrowly scoped generated header for simple GECC counter access rather than full UMC error-management support.
