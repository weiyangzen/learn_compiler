# Research: sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-common.h

Source group: `group-004369-ad4dca61284f`
Grouped report: `Docs/researches/groups/group-004369-ad4dca61284f_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-common.h`
Purpose: central MT8189 audio-platform definitions: rate enums, memif/DAI/IRQ IDs, clock-gate IDs, MCK IDs, private driver state, and DAI registration prototypes.

- Important symbols/config:
  - Rate enums exist in several encodings:
    - generic `MTK_AFE_RATE_*`
    - hardware IPM 2.0 encoded values `MTK_AFE_IPM2P0_RATE_*`
    - reduced memif/PCM rate enums
  - Resource namespaces:
    - memifs and DAIs in a single enum (`MT8189_MEMIF_*`, then `MT8189_DAI_*`)
    - IRQ IDs (`MT8189_IRQ_*`) plus custom IRQs (`MT8189_CUS_IRQ_*`)
    - audio clock-gate IDs (`MT8189_AUDIO_*`, `MT8189_CG_*`, `MT8189_PDN_*`)
    - MCK IDs (`MT8189_*_MCK`)
  - `struct mt8189_afe_private` stores:
    - resolved clocks and PMIC regmap
    - per-DAI private pointers
    - MTKAIF protocol/calibration state
    - ADDA/vs1 voting booleans
    - MCK rates and channel-merge settings
- Dependencies:
  - Includes `mt8189-reg.h` and shared MediaTek base AFE header `../common/mtk-base-afe.h`.
  - Registration prototypes imply separate implementation files for ADDA/I2S/PCM/TDM.
- Integration role:
  - This is the shared in-memory schema for the whole MT8189 driver stack; clock code, PCM code, and DAI code all key off these enums and `platform_priv`.
  - The `dai_priv[]` array suggests per-DAI extension objects managed by registration helpers.
- Risks:
  - Several enums are externally coupled to array indexes and register programming tables; reordering is a behavioral change.
  - MTKAIF calibration arrays are size `4`, but visible machine-driver logic elsewhere may only use subsets; consumers must agree on lane meaning.
  - Boolean power/voter fields (`is_adda_dl_on`, `is_mt6363_vote`, etc.) imply cross-file stateful coordination that can be fragile if not updated consistently.
- Study notes:
  - This header is the best entry point for MT8189 driver architecture: it reveals all logical endpoints and the shape of the driver-private state before reading implementation files.
