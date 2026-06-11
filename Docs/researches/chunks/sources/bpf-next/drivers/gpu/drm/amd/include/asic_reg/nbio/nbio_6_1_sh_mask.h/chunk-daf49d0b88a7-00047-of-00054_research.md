## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask/shift header for NBIO 6.1 PHY registers, specifically Synopsys/DWC `E12MP_PHY_X4_NS_X4_3` lane definitions. It contains only preprocessor constants, no functions or types. The visible region starts mid-definition for lane 2 and ends mid-definition for lane 3, so this is a partial view.

Important symbols are `#define` pairs ending in `__SHIFT` and `_MASK`. Each register field has a shift offset and a bit mask, generally for 16-bit register fields with masks like `0xFFFFL`, `0x7FFFL`, `0x8000L`, etc. The naming convention encodes block, lane, register, and field, for example:
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE2_DIG_RX_STAT_*`
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE2_DIG_ANA_*`
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE3_DIG_ASIC_*`
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE3_DIG_TX_PWRCTL_*`
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE3_DIG_RX_ADPTCTL_*`

The chunk covers PHY control/status areas including RX adaptation, DFE tap status, slicer controls, TX/RX analog override outputs, calibration DAC controls, VCO/CDR calibration, lane ASIC override/input/output mirrors, TX/RX power-state programming, LBERT test control/error counters, DPLL frequency bounds, and statistic/match counters. Lane 2 content is mostly late RX adaptation/stat/analog register fields; lane 3 content begins at ASIC lane overrides and continues through power, calibration, adaptation, stat, and analog fields. Many lane 3 definitions mirror lane 2 with identical bit layouts but lane-specific macro names.

Dependencies are purely preprocessor-level. Consumers are expected to include this header together with address/register-name headers and use these constants in MMIO register access helpers. The constants do not themselves provide register addresses or access semantics; they only define field extraction/insertion positions. The `L` suffix gives the masks type `long`, which is typical in these generated AMD register headers and matters for macro arithmetic in C.

Integration role: this file is ABI/binary-tooling relevant because these masks encode the hardware register layout used by the AMD DRM driver to program GPU PHY/NBIO behavior. Any mismatch between mask/shift values and hardware spec can cause incorrect bit programming, affecting link training, power sequencing, calibration, loopback, or diagnostics. The visible macros are likely consumed by low-level driver code through generated register access patterns, not called directly.

Risks:
- The chunk begins and ends mid-file, so include guards, generator metadata, register address counterparts, and neighboring lane definitions are not visible.
- These definitions are repetitive and lane-indexed; copy/generation errors can silently target the wrong lane or field width.
- Reserved fields are explicitly masked. Driver writes must avoid unintentionally setting reserved bits unless hardware documentation requires it.
- Some names appear typo-like or vendor-specific, such as `ASM1_DON`, `FREG_TUNE`, `PHUG/FRUG`, `shor_en_reg`; do not “clean up” names without checking the generator/source spec.
- Several fields are enables for override paths (`*_OVRD_EN`, `EN`, `DISABLE`, reset bits). Incorrect use can bypass normal PHY sequencing.

Study notes: read these macros as a hardware schema rather than hand-written logic. For a field value, callers typically clear with `~MASK`, then shift the value by `__SHIFT` and mask it. Compare lane 2 and lane 3 definitions when studying generated consistency, but do not assume missing lane sections are identical beyond what is visible here.
