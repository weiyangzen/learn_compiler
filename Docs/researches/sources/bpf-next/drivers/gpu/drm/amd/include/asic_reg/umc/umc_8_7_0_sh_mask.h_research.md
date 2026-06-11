# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_7_0_sh_mask.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_7_0_sh_mask.h`
- Purpose: bitfield map for UMC 8.7.0 GECC and MCA registers.
- Important symbols/configuration: adds `UMCCH0_0_GeccErrCntSel__GeccErrCntCsSel` and mask, exposes the same broad `STATUST0` status bits as 8.10.0, and gives a more detailed `ADDRT0` split with `LSB` and `Reserved` fields.
- Dependencies/integration: intended to be used with the matching 8.7.0 offset header; the `GeccErrCntCsSel` selector suggests software can choose a count source before reading `GeccErrCnt`.
- Risks: reserved/LSB fields in `ADDRT0` mean naive full-register writes or simplistic address reconstruction can corrupt meaning; field coverage differs subtly from 8.10.0 and 8.14.0 despite similar names.
- Study notes: this header is the richest of the UMC set for studying evolution, because it shows both an extra GECC selector field and a more explicit address register decomposition than later variants.
