## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for DPCS 3.1.4. It defines C preprocessor constants for register field shifts and masks, mostly 16-bit `...__SHIFT` and `..._MASK` values used by driver code to compose, extract, or update MMIO/indirect register fields.

Important symbol families visible here:

- `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_*`: PCS cross-interface fields for raw lane 3 TX/RX control, override input/output, PCS input/output, RX adaptation status/FOM, TX pre/main/post direction, lane number, ATE override, equalization override, term control, RX phase calibration, and master MPLL loop.
- `DPCSSYS_CR2_RAWLANE3_DIG_FSM_*`: lane FSM override, status, memory address monitor, fast calibration/adaptation flags, common calibration status, lock bits, TX DCC flags/status, OCLA controls, and RX IQ phase offset.
- `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_*`: IRQ status, clear, and mask fields for RX/TX reset/request/rate/pstate/adapt events, lane transceiver mode, RX phase-2 calibration, loopback enable, and DCC on-demand IRQs.
- `DPCSSYS_CR2_RAWLANE3_DIG_PMA_XF_*`: PMA cross-interface override and status fields for lane MPLL enables, supervisor state, TX/RX request/reset/data-enable overrides, lane retune, MPHY/PWM controls, and RX IQ phase adjust map.
- `DPCSSYS_CR2_RAWLANE3_DIG_TX_CTL_*` and `...RX_CTL_*`: TX/RX control FSM, clock, DCC continuous status, OCLA, LOS mask, data-enable override counters, and continuous adaptation/off-cancellation status.
- `DPCSSYS_CR2_RAWAONLANE{0,1,2,3}_DIG_*`: repeated always-on lane register fields for analog adaptation, DFE taps, slicer controls, common calibration status, fast flags, MPLL disable/background control, TX/RX disable overrides, LOS/sigdet controls, stats, RX PMA overrides, DCC calibration code banks, firmware config words, and lane transceiver mode.

The file has no functions, types, or runtime logic in this chunk. Its dependencies are implicit: consumers must include this header alongside the matching register-address header and AMDGPU register access helpers. The naming convention encodes register block, lane, register, field, and whether the constant is a shift or mask.

Integration role: this header is ABI/binary-tooling-relevant because these constants must match hardware register layout exactly. Driver code can use masks like `0x0070L` plus corresponding shifts like `0x4` to write fields such as `RX_LOS_THRSHLD_OVRD_VAL`, or single-bit masks such as `0x0001L` for status/enable bits. The repeated AON lane definitions suggest lane-indexed hardware programming where source may select a lane-specific register name rather than compute offsets.

Risks and pitfalls:

- The chunk starts mid-definition and ends truncated at `DPCSSYS_CR2_RAWAONLANE3_DIG_RX_IQ_`, so this is only a partial view of the header.
- Reserved fields are defined as masks/shifts; writing them accidentally could alter undocumented hardware behavior.
- Many fields use paired `*_OVRD_VAL` and `*_OVRD_EN` bits. Setting a value without its enable bit, or leaving an enable bit set unintentionally, can produce confusing hardware state.
- Lane families are highly repetitive. Copy/paste errors between `RAWLANE3` and `RAWAONLANE{0,1,2,3}` or between RX/TX fields would compile cleanly but target the wrong hardware field.
- Masks use `L` suffix and assume C integer promotion behavior suitable for register operations; callers should preserve expected register width and avoid sign/width surprises in helper macros.

Study notes: read this as a hardware schema, not implementation logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; field width is derivable from the mask. Focus on grouped register comments to understand subsystem boundaries: PCS/PMA interfaces, FSM control/status, IRQ handling, TX/RX control, always-on lane analog/adaptation state, and calibration/firmware knobs.
