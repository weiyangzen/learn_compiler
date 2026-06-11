# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn201/dcn201_hubbub.h

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn201/dcn201_hubbub.h`
- Purpose: declares DCN2.01 register/mask lists and constructor.
- Important symbols: `HUBBUB_REG_LIST_DCN201` is smaller than DCN20, only carrying common + VM watermark + CRC registers; `HUBBUB_MASK_SH_LIST_DCN201` is likewise trimmed.
- Dependencies: includes `dcn20_hubbub.h`.
- Integration role: pairs with the DCN201 constructor to define the reduced register surface.
- Risks/study notes: header confirms that the DCN201 specialization intentionally lacks the broader VM aperture register set used by full DCN20.
