## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a C preprocessor register-field definition header for AMD DPCS 4.2.0 hardware. It defines `__SHIFT` and `_MASK` constants for many 16-bit control/status registers under `DPCSSYS_CR1_*` and `DPCSSYS_CR2_*`. There are no functions, types, or executable logic in the visible chunk.

Important symbol families:

- `DPCSSYS_CR1_LANEX_*`: lane-local TX/RX analog and digital controls, including signal detect overrides, TX DCC DAC calibration, TX/RX power overrides, ATB measurement selectors, RX CDR/slicer/power/calibration fields, raw PCS/PMA interface override fields, IRQ status/clear/mask fields, and FSM fast-calibration/status flags.
- `DPCSSYS_CR1_RAWLANEX_DIG_PCS_XF_*`: raw PCS cross-interface controls for TX/RX request/reset/rate/width/pstate/loopback/data-enable/adaptation/equalization handshakes.
- `DPCSSYS_CR1_RAWLANEX_DIG_FSM_*`: firmware/state-machine control and observability fields such as `FSM_JMP_ADDR`, `FSM_OVRD_EN`, `STATE`, `CMD_RDY`, fast RX calibration/adaptation flags, lock bits, and DCC status.
- `DPCSSYS_CR2_SUP_DIG_*`: supervisor/common digital controls for refclk, MPLLA/MPLLB dividers, HDMI clocks, PLL override inputs, SSC parameters, fractional-N PLL fields, charge-pump settings, ASIC-input mirrors, bandgap, level controls, and supervisor override status.
- `DPCSSYS_CR2_SUP_ANA_*`: supervisor analog fields for prescaler, rtune, bandgap, MPLLA/MPLLB analog override/control/ATB/measurement registers.

The constants follow a regular pattern: each register field has a bit position macro ending in `__SHIFT` and a corresponding bitmask ending in `_MASK`, usually constrained to the low 16 bits, for example `0x0000FFFFL`, `0x00000001L`, or reserved ranges like `0x0000FFE0L`. Multi-bit fields are represented by contiguous masks, such as PLL multipliers, SSC peak/stepsize fragments, RX equalization values, and VCO/ref load values.

Dependencies are minimal and implicit: this header depends only on the C preprocessor and integer literal handling. It is intended to be included by AMD DRM register-access code that composes or extracts hardware register fields using the shift/mask pairs. The visible chunk itself does not include helper macros, include guards, register addresses, or consumers.

Integration role: this file is ABI/binary-tooling relevant because these constants encode the hardware register layout used by the driver when programming display PHY/DPCS blocks. The `CR1` section appears lane-oriented, while the later `addressBlock: dpcssys_cr2_rdpcstxcrind` comment marks a transition to CR2 supervisor/common register fields. Correct values are critical for MMIO/indirect register programming, hardware bring-up, calibration, link training, IRQ handling, and diagnostics.

Risks:

- The chunk starts mid-definition and ends mid-line, so surrounding include guards, earlier CR1 definitions, and the remainder of `DPCSSYS_CR2_SUP_ANA_MPLLB_CTR1` are not visible.
- Manual edits are high risk: a wrong shift/mask silently writes the wrong hardware bit.
- Many fields are override enables paired with override values; setting value bits without the matching enable, or vice versa, can create misleading behavior.
- Reserved and `NC*` fields are explicitly masked; driver code should avoid modifying them unless hardware documentation requires it.
- Names include hardware-source spellings such as `TRESH`, `FITER`, lowercase field names, and `RESERVED`; these should not be “cleaned up” casually because consumers may depend on exact macro names.

Study notes: read these definitions as generated hardware metadata, not hand-authored logic. For each register, identify value fields, override-enable fields, status/ack bits, and reserved bits. When tracing driver usage, search for the full register prefix plus either `_MASK` or `__SHIFT` to find callers that pack/unpack these fields.
