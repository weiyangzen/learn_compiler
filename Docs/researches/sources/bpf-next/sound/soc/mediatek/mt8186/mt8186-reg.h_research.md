# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-reg.h

Source group: `group-004367-803f16894ffb`
Grouped report: `Docs/researches/groups/group-004367-803f16894ffb_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-reg.h`
- Purpose: central MT8186 audio hardware register map and bitfield definition header.
- Important symbols: thousands of `*_SFT`, `*_MASK_SFT`, and register-offset macros for AFE top control, memifs, I2S, PCM, gains, ASRC, interconnect, IRQs, secure routing, and ETDM/TDM; helper macros such as `ETDM_IN_CON2_MULTI_IP_CH(x)`, `ETDM_IN_CON3_FS(x)`, `ETDM_IN_CON4_FS(x)`; `AFE_MAX_REGISTER` caps the valid register range.
- Dependencies/integration: nearly every `regmap_update_bits()` or `regmap_write()` in the visible MT8186 sources depends on these definitions, typically via `mt8186-afe-common.h`.
- Integration role: this file is the hardware ABI for the entire driver family. It determines how DAI code translates ALSA concepts into register programming.
- Risks: many fields have nearly identical names across register blocks, so cross-using the wrong macro can silently “work” if layouts happen to match; helper macros encode hardware expectations directly, making mistakes hard to catch without silicon behavior; the file is large enough that review coverage is inherently difficult.
- Study notes: the address table also exposes functionality beyond the subset analyzed here, including extra memifs, secure-mask routing, and ETDM output support.
