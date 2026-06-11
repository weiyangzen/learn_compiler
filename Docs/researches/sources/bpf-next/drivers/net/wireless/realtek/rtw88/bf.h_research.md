# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/bf.h

Source group: `group-002880-4694711edff0`
Grouped report: `Docs/researches/groups/group-002880-4694711edff0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/bf.h`
- Purpose: beamforming-specific register map, bit definitions, small parameter structs, and helper wrappers for chip beamforming callbacks.
- Important symbols: register addresses like `REG_TXBF_CTRL`, `REG_ASSOCIATED_BFMER0_INFO`, `REG_MU_TX_CTL`, `REG_WMAC_MU_BF_CTL`; bit masks such as `BIT_MASK_BEAMFORM`, `BIT_MASK_CSI_RATE`, `BIT_MASK_R_MU_TABLE_VALID`; parameter structs `cfg_mumimo_para` and `mu_bfer_init_para`.
- Dependencies: depends on `struct rtw_dev`, `rtw_vif`, `rtw_bfee`, mac80211 types, and chip ops supplied elsewhere. Inline wrappers call optional chip methods `config_bfee`, `set_gid_table`, and `cfg_csi_rate`.
- Integration role: provides the shared ABI for `bf.c` and chip backends. The inline wrappers are the extension points where chip code can override or augment generic behavior.
- Risks: register constants and bit encodings are hardware-facing and brittle; helper wrappers silently no-op when chip ops are missing, so unsupported hardware can fail by omission rather than explicit error.
- Study notes: read this file together with `bf.c`; the header defines the programming surface, while `bf.c` shows the actual sequencing.
