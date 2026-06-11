# Research: sources/bpf-next/sound/soc/mediatek/mt2701/mt2701-reg.h

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt2701/mt2701-reg.h`
Register and bitfield header for MT2701 audio hardware. It defines AFE/ASYS register offsets, memif address registers, BT merge controls, I2S control bits, and helper macros such as `ASYS_I2S_CON_FS_SET()` and `AFE_MEMIF_PBUF_SIZE_DLM_CH(x)`. Integration role is ABI-critical: every `regmap_update_bits()` in the platform and machine drivers uses these constants directly. Study note: this file is the quickest way to map DAPM/DAI behavior back to hardware registers; bit meanings like `ONE_HEART_MODE`, `IN_PHASE_FIX`, and DLM interleave settings are especially important.
