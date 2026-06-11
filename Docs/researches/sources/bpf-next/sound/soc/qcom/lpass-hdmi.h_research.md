# Research: sources/bpf-next/sound/soc/qcom/lpass-hdmi.h

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/lpass-hdmi.h`
- Purpose: HDMI/DisplayPort-specific LPASS register constants, bit encodings, address helper macros, and regmap-field aggregate structs shared by Qualcomm LPASS HDMI code.
- Important symbols: `LPASS_*` constants for legacy mode, DP audio bit width, sampling frequency, mute/reset flags, masks/shifts; address macros like `LPASS_HDMI_TX_CTL_ADDR(v)` and per-port channel/DMA helpers.
- Data model: small wrapper structs (`lpass_sstream_ctl`, `lpass_dp_metadata_ctl`, `lpass_hdmi_tx_ctl`, `lpass_hdmitx_dmactl`, `lpass_vbit_ctrl`) group `struct regmap_field *` handles by register function.
- Dependencies: `linux/regmap.h`; assumes `struct lpass_variant` members from `lpass.h`; exports `asoc_qcom_lpass_hdmi_dai_ops`.
- Integration role: this is the ABI between SoC-specific variant tables and generic HDMI stream/DMA control code.
- Risks/study notes: macro-heavy API means field/member naming must match variant struct exactly; bit constants are raw hardware values, so changing them is ABI-sensitive; `hdmi_DP_addr` capitalization is non-idiomatic and must stay consistent with callers.
