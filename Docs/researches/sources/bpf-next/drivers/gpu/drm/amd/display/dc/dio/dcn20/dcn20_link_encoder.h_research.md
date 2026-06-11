# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_link_encoder.h

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_link_encoder.h`
- Purpose: Declares DCN20 link encoder extensions, especially DPCS/UNIPHY register lists and PHY configuration structs.
- Important symbols: `LINK_ENCODER_MASK_SH_LIST_DCN20`, `DPCS_DCN2_REG_LIST`, `LE_DCN2_REG_LIST`, `struct mpll_cfg`, `struct dpcssys_phy_seq_cfg`, and `struct dcn20_link_encoder`.
- Dependencies/integration: Builds directly on `dcn10_link_encoder.h`; the extended shift/mask lists enable the DCN20 `.c` file to address DPCS, FEC, AUX tuning, and alt-mode status bits.
- Risks/study notes: `mpll_cfg` and `dpcssys_phy_seq_cfg` are effectively hardware programming schemas. Any field misinterpretation would affect link bring-up, particularly on the VBIOS-bypass path.
