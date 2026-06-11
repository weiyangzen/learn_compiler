## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

This chunk is a generated-style register-offset table for AMD DCE 12.0 display hardware. It defines `#define` macros mapping symbolic register names to MMIO offsets, plus companion `*_BASE_IDX` macros, for repeated display pipeline blocks: DisplayPort (`DP0` through `DP6`), digital encoders (`DIG1` through `DIG6`), and PHY-related blocks (`DCIO_UNIPHY*`, `DC_COMBOPHY*`).

Important symbol families visible here:
- `mmDP{N}_*`: DisplayPort link/pipeline registers for each instance, including link control (`DP_LINK_CNTL`), stream/timing (`DP_VID_*`, `DP_MSA_*`), PHY training/test (`DP_DPHY_*`, `DP_HBR2_*`), CRC/status, secondary packet/audio framing (`DP_SEC_*`), and multi-stream transport scheduling (`DP_MSE_*`).
- `mmDIG{N}_*`: digital output/encoder registers per instance, covering front/back end control (`DIG_FE_CNTL`, `DIG_BE_CNTL`), HDMI packetization (`HDMI_*`), audio formatter state (`AFMT_*`), TMDS controls (`TMDS_*`), CRC/test-pattern support, and lane enable/version.
- `mmDCIO_UNIPHY{0,1}_UNIPHY_MACRO_CNTL_RESERVED*`: large reserved register ranges exposed as named offsets, likely kept for address completeness rather than active programming.
- `mmDC_COMBOPHYCMREGS0_*`, `mmDC_COMBOPHYTXREGS0_*`, `mmDC_COMBOPHYPLLREGS0_*`: combo-PHY common, per-lane TX, and PLL control registers, including fuse, power/reset, deemphasis, per-lane TX command buses, and PLL frequency/bandwidth/calibration knobs.

Configuration/layout notes visible in the chunk:
- `// addressBlock:` comments partition the file into hardware sub-blocks and show a per-block `base address`; the offsets themselves are already absolute within this ASIC register map.
- Instance blocks are highly regular: `DP1` is essentially `DP0 + 0x100`, `DIG2` is `DIG1 + 0x100`, etc. That regularity suggests machine generation and makes cross-instance reasoning straightforward.
- Every macro in this excerpt uses `*_BASE_IDX 2`, so consumer code likely indexes these registers through a shared register-base table entry rather than per-block custom indices in this generation.

Dependencies and integration role:
- This header is data-only; it depends on downstream register access helpers and on companion mask/shift headers to make the offsets meaningful.
- Driver code that programs link training, HDMI/TMDS output, AFMT audio, CRC/test paths, or PHY bring-up will use these constants as the address source for MMIO reads/writes.
- The PHY sections sit below the logical DP/DIG blocks, so they likely support lower-level bring-up, signal integrity tuning, and board/ASIC-specific calibration.

Risks and caveats:
- This is not self-describing behaviorally; names encode intent, but field semantics live elsewhere. Using an offset without the matching bitfield definitions would be error-prone.
- The `UNIPHY` reserved names and the `COMBOPHY*` names overlap numerically in this chunk (`0x213e` onward), indicating multiple symbolic views over the same address space. Consumers must use the correct block interpretation.
- Because of the repeated structure, copy/paste or generation drift would be hard to spot manually; wrong-instance access would still look syntactically plausible.
- Reserved registers are exposed but should not be assumed safe to touch.

Study notes:
- Read this file as an address dictionary, not logic.
- Group the DP registers by task: link/stream setup, PHY training, secondary packets/audio, and MSE/MST support.
- Group DIG registers by output mode: HDMI/AFMT/TMDS versus generic CRC/test controls.
- For reverse-mapping runtime behavior, the most useful anchors in this chunk are `DP_LINK_CNTL`, `DP_DPHY_TRAINING_PATTERN_SEL`, `DP_SEC_*`, `HDMI_*`, `AFMT_*`, `TMDS_*`, and the combo-PHY PLL/TX controls.
