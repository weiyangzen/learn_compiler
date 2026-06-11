## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register field header. It defines preprocessor constants for bit shifts and masks for C20 PHY register fields, primarily DisplayPort/HDMI PHY lane, supervisor, PLL, calibration, signal detect, margining, and analog-control blocks. There is no executable logic here; its purpose is ABI-adjacent hardware description used by driver code to compose, extract, and preserve register bitfields.

Important symbols are all `#define` constants following the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible chunk covers several address blocks:

- `c20_phy_lane0_pipe1_rdpcspipemsgbusind` and `c20_phy_lane1_pipe1_rdpcspipemsgbusind`: per-lane PIPE/LPC PHY controls for RX margining, RX polarity/equalization, elastic buffer behavior, TX de-emphasis, TX margin/swing, HDP TX controls, VDR read/write address/data windows, custom SerDes rate, HDMI rate, LFPS, EQ overrides, recalibration, and deskew.
- `c20_phy_cr2_rdpcspipecrind`: common/supervisor PHY controls including IDCODE, refclock overrides, MPLLA/MPLLB divider and PLL overrides, HDMI mode, SSC/fractional PLL controls, ASIC-facing input/output mirrors, RTUNE configuration/status, bandgap/reference power timing, MPLL/UPLL power-control FSM state/timing, analog transfer/status, and analog CREG bitfields.

Dependencies are implicit: this header depends on C preprocessor inclusion by AMDGPU/DCN code and on matching register address definitions elsewhere. The constants are meant to be used with register access helpers/macros that shift and mask values. The suffix `L` on masks makes them long integer constants, matching common kernel register macro style.

Integration role: this file is part of the AMD DRM register-description layer. Driver implementation code can use these constants to set hardware state without hardcoding raw bit positions. The lane0/lane1 duplication indicates consumers may select lane-specific register names while using identical field layouts. The `*_OVRD_*`, `*_ASIC_IN`, and `*_ASIC_OUT` groups distinguish override paths from normal ASIC-driven signal mirrors, which is important for low-level PHY bring-up, diagnostics, and mode programming.

Risks and caveats:

- This is hardware-contract data. A wrong mask or shift can silently program the wrong PHY bit, affecting display link training, PLL lock, signal detection, calibration, or power sequencing.
- Many fields are reserved; writers must preserve reserved bits unless hardware documentation explicitly says otherwise.
- Several multiword values are split across registers, such as SSC step/peak fields and VDR address/data low/high fields. Callers must compose these consistently.
- Repeated lane definitions are highly copy-paste/generated; mismatches between lane0 and lane1 constants would be easy to miss in review.
- Override-enable fields commonly sit next to override-value fields. Setting a value without its enable bit, or leaving enable asserted, can produce confusing hardware behavior.

Study notes:

- Treat this header as a register schema, not business logic.
- Learn the naming convention first: long names encode PHY instance, lane/pipe/address block, register, field, and whether the macro is a shift or mask.
- Group related fields by hardware function: RX adaptation/sigdet, PIPE margining, TX equalization, PLL/SSC, RTUNE, power FSM, and analog controls.
- When reading driver code that uses these constants, verify both the mask and shift are applied together and that reserved bits are preserved through read-modify-write operations.
