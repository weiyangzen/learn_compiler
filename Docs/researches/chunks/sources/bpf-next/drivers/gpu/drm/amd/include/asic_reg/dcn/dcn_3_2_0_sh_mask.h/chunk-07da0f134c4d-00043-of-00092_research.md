## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly 16-bit fields, for C20 PHY CR1 lane RX/TX control blocks. The visible content is purely preprocessor metadata: no functions, structs, includes, or executable logic appear in this slice.

Important symbol pattern: each register group is introduced by a comment like `//C20_PHY_CR1_LANE3_DIG_RX_PWRCTL_RX_CTL`, followed by field constants named:

```c
REGISTER__FIELD__SHIFT
REGISTER__FIELD_MASK
```

Major visible areas include:

- `C20_PHY_CR1_LANE3_DIG_RX_PWRCTL_*`: RX power-state enable/reset/timing/status fields.
- `C20_PHY_CR1_LANE3_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields.
- `C20_PHY_CR1_LANE3_DIG_RX_CDR_*`: clock/data recovery control, spread-spectrum counters, gain override, and status fields.
- `C20_PHY_CR1_LANE3_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status for CTLE, VGA, ATT, DFE taps, slicer offsets, SSM, IQC, and calibration support.
- `C20_PHY_CR1_LANE3_DIG_ANA_XF_RX_*`: analog RX interface override/status/calibration fields.
- `C20_PHY_CR1_RAWLANE0_DIG_TX_*` and `C20_PHY_CR1_RAWLANE0_DIG_RX_*`: raw lane 0 TX/RX PCS/FW/PMA cross-interface fields, IRQ controls, context config, lane loopback, reset/request/ack, power state, rate, width, and adaptation controls.

Dependencies are implicit: these constants are intended to be consumed by AMDGPU/DCN register access helpers elsewhere, typically for read-modify-write operations where a field value is shifted by `__SHIFT` and masked by `_MASK`. The header itself has no visible dependency declarations in this chunk.

Integration role: this file bridges register specifications and driver code. It gives stable symbolic names for hardware bit layouts so display/PHY code can program DCN 3.2.0 RX/TX lanes without hard-coded bit positions.

Risks:

- The file is highly hardware-specific; incorrect masks or shifts can silently program the wrong PHY bits.
- Reserved fields are explicitly named and masked; callers should avoid writing them unless hardware documentation requires it.
- Some visible names look suspicious or typo-like, such as `NUN_BIN_STEPS` and `RX_P0_ANA_BLEEDER_EN` under a `P2` register, but this may reflect source register definitions rather than hand-written mistakes.
- The chunk begins and ends mid-file, including a truncated trailing `#defin`, so completeness and guard/include context are unavailable here.

Study notes: treat this as generated ABI/register-description source rather than normal C logic. To understand usage, search consumers for complete register names or field names, especially `RX_PWRCTL`, `RX_ADPTCTL`, `RAWLANE0_DIG_TX`, and `RAWLANE0_DIG_RX`. Use masks with matching shifts from the same register group only; similarly named fields recur across RX/TX, PCS/FW/PMA, and override/input/output paths.
