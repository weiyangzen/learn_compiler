## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, almost entirely under the `C20_PHY_CR0_*` namespace. The visible portion covers common PHY, supervisor, MPLL, analog transfer, AON, context, calibration, SRAM, firmware, APB, and lane-0 register fields.

Important symbol patterns:

- Each register field has paired constants:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Values are mostly 16-bit register masks using `L` suffix, for example `0xFFFFL`, `0x8000L`, `0x003FL`.
- The visible registers are organized by comment markers like `//C20_PHY_CR0_SUP_DIG_MPLLA_SSC_OVRD_IN_0`.
- Major visible groups:
  - `SUP_DIG_MPLLA_*` and `SUP_DIG_MPLLB_*`: MPLL A/B override, ASIC input, SSC, bandwidth, VCO, calibration, divider clock, and power-control fields.
  - `SUP_DIG_ASIC_*`, `SUP_DIG_LVL_*`, `SUP_DIG_RTUNE_*`: PHY reset, reference clock, HDMI mode, voltage/termination levels, retune configuration/status.
  - `SUP_DIG_ANA_XF_*`: analog/digital transfer status and override fields for BG, REF, MPLLA, MPLLB, PMIX, RTUNE, and supervisor analog control registers.
  - `RAWCMN_DIG_*`: raw common digital control, clock gate, ATE ALU, firmware/config status, context selection/configuration, AON tuning, power gating, SRAM, APB, and metadata fields.
  - `LANE0_DIG_*`: chunk begins lane-0 ASIC/lane override fields and truncates during `C20_PHY_CR0_LANE0_DIG_ASIC_TX_OVRD_IN_0`.

Dependencies are implicit C preprocessor usage only. This header does not include functions, structs, or includes in the visible chunk; it is consumed by AMD DRM/DCN driver code that needs stable symbolic names for hardware register bit extraction and composition. The ABI-relevant role is register programming: these constants define exact bit positions for MMIO/register writes and reads.

Risks:

- The file is likely generated from hardware register specs; manual edits can silently break hardware programming.
- Reserved fields are explicitly masked and shifted. Callers should avoid writing nonzero reserved bits unless hardware documentation says otherwise.
- Some related fields are split across registers, such as SSC peak/step MSB/LSB and fractional quotient/denominator/remainder fields, so caller code must assemble values carefully.
- This chunk starts mid-definition and ends mid-line (`#d`), so it is only a partial view and cannot confirm file guards, includes, full lane coverage, or whether adjacent macros are complete.
- Many override registers pair value bits with `*_OVRD_EN` bits. Setting a value without its override-enable bit may have no effect; setting override enables incorrectly can bypass normal PHY sequencing.

Study notes:

- Treat this as a hardware register map, not handwritten control logic.
- The `MPLLA`/`MPLLB` duplication is intentional: compare A/B variants before assuming fields align exactly.
- Focus on field width by reading masks, not just shift names. Example: `MPLLA_MULTIPLIER_MASK 0x0FFFL` is 12 bits, while several status/control fields are single-bit.
- For debugging register values, apply `(value & MASK) >> SHIFT`; for writes, clear with `~MASK` then OR `(field << SHIFT) & MASK`.
- The `RAWCMN_DIG_AON_*` region appears important for always-on firmware/SRAM/calibration state, while `SUP_DIG_*` appears closer to PHY supervisor and analog control.
