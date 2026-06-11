# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_reg.h

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_reg.h`
- Purpose: register offsets and bitfield definitions for the Hibmc DP block and associated SERDES host block.
- Important symbols/config: AUX/HPD/PHY/video/timing/interrupt registers; SERDES offsets and fixed TX de-emphasis values; `HIBMC_DP_INTSTAT`/`HIBMC_DP_INTCLR` are absolute MMIO offsets outside the local DP base window.
- Dependencies: Linux bitfield macros like `BIT()`/`GENMASK()`.
- Integration role: canonical hardware interface layer used by all Hibmc DP source files.
- Risks/study notes: mixed local offsets and large absolute offsets make base arithmetic important; several symbolic constants encode hardware policy values rather than pure layout.
