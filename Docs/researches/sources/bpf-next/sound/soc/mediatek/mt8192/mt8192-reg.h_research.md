# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-reg.h

Source group: `group-004372-ad1a75189b04`
Grouped report: `Docs/researches/groups/group-004372-ad1a75189b04_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-reg.h`
- Purpose: hardware register ABI header for MT8192 audio; defines bitfields and absolute offsets for AFE, ADDA, MEMIF, IRQ, I2S, TDM, HDMI, MTKAIF, ASRC, sidetone, and secure-routing blocks.
- Important symbols/config: `_SFT`/`_MASK`/`_MASK_SFT` bit macros, register offsets like `AFE_DAC_CON0`, `AFE_AUD_PAD_TOP`, `AFE_IRQ_MCU_*`, `AFE_TDM_CON*`, and global bounds/constants `AFE_MAX_REGISTER`, `AFE_IRQ_STATUS_BITS`, `AFE_IRQ_CNT_MASK`.
- Dependencies: consumed by low-level MT8192 driver code through `regmap_update_bits()`/`regmap_read()`; this file itself is data-only and forms part of the SoC-to-driver hardware contract.
- Integration role: central source of truth for register programming, especially relevant to the machine-driver calibration path shown above (`AFE_AUD_PAD_TOP`) and any DMA/IRQ/memif control logic elsewhere in the MT8192 stack.
- Risks: macro namespace is very flat and many names are reused across different register sections (`BCK_INV_*`, `INV_LRCK_*`, `I2S_ONOFF_NOT_RESET_CK_ENABLE_*`), which is easy to misuse during maintenance; wrong values here would silently corrupt hardware programming across the whole driver family.
- Study notes: the file is easiest to navigate by block: first bitfields grouped by register, then the register address map near the bottom. The memif control registers and `AFE_DAC_CON0` bits line up directly with the FE/BE names in the MT8192 machine driver.
