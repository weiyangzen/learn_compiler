# Research: sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-reg.h

Source group: `group-004366-e0cf0edb20ba`
Grouped report: `Docs/researches/groups/group-004366-e0cf0edb20ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-reg.h`
- Purpose: SoC register map and bitfield catalog for the MT8183 audio front end. It defines MMIO offsets, terminal `AFE_MAX_REGISTER`, IRQ status width, and per-register shift/mask helpers consumed by driver code.
- Important symbols: large address block for memifs (`AFE_DL*`, `AFE_VUL*`, `AFE_AWB*`), transport blocks (`AFE_I2S_CON*`, `PCM*_INTF_CON*`, `AFE_TDM_CON*`, `AFE_HDMI_*`), clock/IRQ control (`AFE_HD_ENGEN_ENABLE`, `AFE_IRQ_MCU_*`), and analog/ADDA controls (`AFE_ADDA_*`, sidetone, sinegen).
- Integration role: this is the hardware ABI for register programming; all regmap writes in MT818x AFE drivers depend on these offsets and bit encodings being exact.
- Risks: many generic macro names are reused across different register sections (`INV_LRCK_SFT`, `I2S_ONOFF_NOT_RESET_CK_ENABLE_SFT`, etc.), so call sites must rely on context rather than unique names; any mismatch between offsets and silicon/manual becomes a silent hardware-control bug.
- Study notes: the header is organized by functional block, so tracing playback/capture paths is easiest by grouping memif control, interface control, IRQ, and clock-engine registers rather than reading linearly.
