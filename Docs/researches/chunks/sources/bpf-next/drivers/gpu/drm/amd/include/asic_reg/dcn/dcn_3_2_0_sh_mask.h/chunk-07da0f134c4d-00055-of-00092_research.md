## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It contains C preprocessor `#define`s for shift values and masks for C20 PHY CR2 lane 2 digital TX/RX registers. The file is not executable logic; it is ABI/hardware-description surface used by driver code to compose, extract, and update register fields consistently.

Important symbol families visible here:

- `C20_PHY_CR2_LANE2_DIG_TX_*`: transmit-side power control, DCC, statistics, clock alignment, LBERT test pattern, FIFO, analog override/status, termination, DCC calibration, equalization override, and analog CREG fields.
- `C20_PHY_CR2_LANE2_DIG_ASIC_RX_*`: ASIC-facing RX input/output fields and override registers for reset, invert, data enable, request/ack, power state, rate, width, CDR, DCC, signal detect, VCO, EQ/DFE taps, IQ, and misc fields.
- `C20_PHY_CR2_LANE2_DIG_RX_PWRCTL_*`: RX power-state programming for `P0`, `P0S`, `P1`, `P2`, RX power-up timing, RX control, and RX status.
- `C20_PHY_CR2_LANE2_DIG_RX_VCOCAL_*`: RX VCO calibration controls, timing, status, final counter values, and calibration-done bits.
- `C20_PHY_CR2_LANE2_DIG_RX_CDR_*`: CDR phase detector, spread-spectrum clocking counters, gain override, frequency bounds, and status fields.
- `C20_PHY_CR2_LANE2_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status for CTLE, VGA, ATT, DFE taps, slicers, DAC offsets, SSM, reset controls, and statistic counters.
- `C20_PHY_CR2_LANE2_DIG_ANA_XF_RX_*`: analog RX interface override/status/calibration fields, including power, VCO, signal detect, DAC control, AFE override, slicer/IQ controls, loopback, termination, and status.

Each register block follows the same convention: a comment names the register, then symbols ending in `__FIELD__SHIFT` define the bit position and symbols ending in `__FIELD_MASK` define the bit mask. Masks are mostly 16-bit values with `L` suffixes, suggesting these registers or register slices are 16-bit fields even if accessed through wider MMIO paths.

Dependencies are purely preprocessor-level. Driver implementation code elsewhere likely includes this header together with companion address headers and uses the field constants through AMD register helper macros. This chunk itself does not include headers, declare types, or define functions.

Integration role: this header is part of the AMDGPU DRM display hardware register interface. It gives DCN/PHY programming code stable names for lane-specific register fields so higher-level link training, PHY bring-up, power sequencing, calibration, equalization, loopback, and diagnostics code can avoid hard-coded bit literals.

Risks and correctness concerns:

- The file appears generated and very large; manual edits are risky because a wrong shift/mask silently corrupts hardware programming.
- The chunk begins mid-symbol and ends mid-definition, so this is only a partial view. Header guards, includes, adjacent lanes, and companion register-address definitions are not visible here.
- Several fields expose override enables and self-clear-disable controls. Misuse by caller code could leave analog or calibration state forced unexpectedly.
- Reserved masks are named and exposed. Caller code should avoid setting reserved bits unless hardware documentation explicitly requires it.
- One visible oddity is `C20_PHY_CR2_LANE2_DIG_RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN`, where the field name uses `P0` inside a `P2` register family. This may be generated from vendor data, but it is worth treating carefully rather than “correcting” casually.

Study notes: read this as a hardware schema, not as business logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; callers typically shift a field value by `SHIFT`, mask it with `MASK`, then write it through register access helpers. For understanding behavior, group symbols by subsystem: TX power/calibration, RX ASIC interface, RX power/VCO/CDR, RX adaptation/statistics, and analog RX/TX override/status.
