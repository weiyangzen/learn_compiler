## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU DRM register bitfield header. It defines `__SHIFT` and `_MASK` macros for DPCS 4.2.2 `DPCSSYS_CR3_RAWLANE*` registers, mainly for raw lanes 1, 2, and 3. The chunk begins mid-definition, so file guards, includes, and earlier register families are not visible.

Important symbol families visible:

- `DPCSSYS_CR3_RAWLANE{1,2,3}_DIG_FSM_*`: FSM override, monitor, fast calibration, lock, DCC, OCLA, TX EQ update, common calibration status, and RX IQ phase offset fields.
- `DPCSSYS_CR3_RAWLANE{1,2,3}_DIG_IRQ_CTL_*`: RX/TX reset/request/rate/pstate/adapt IRQ status, clear, and mask fields.
- `DPCSSYS_CR3_RAWLANE{1,2,3}_DIG_PCS_XF_*`: PCS-facing TX/RX override/input/output fields, adaptation status, lane number, reserved registers, ATE override, EQ override, term control, and phase-2 calibration bits.
- `DPCSSYS_CR3_RAWLANE{1,2}_DIG_PMA_XF_*`: PMA-facing lane/SUP/TX/RX/MPHY override and input/output fields.
- `DPCSSYS_CR3_RAWLANE{1,2}_DIG_TX_CTL_*` and `DIG_RX_CTL_*`: TX/RX FSM, clock, DCC continuous status, LOS masking, data-enable override, and UPCS OCLA controls.

The configuration model is entirely preprocessor constants. Each register field generally has a shift macro such as `...__FIELD__SHIFT` and a mask macro such as `...__FIELD_MASK`. Most fields are 16-bit register slices, with masks like `0x0000FFFFL`, single-bit flags like `0x00000001L`, and packed multibit fields such as rate/width/pstate, EQ taps, VCO/ref load values, wait counters, and IRQ masks.

Dependencies are not visible in this chunk. The header itself has no functions, types, structs, or includes in the provided view. It is intended to be consumed by lower-level AMD display/DPCS register access code that combines these masks and shifts with separately defined register addresses.

Integration role: this file provides the ABI-like contract between driver code and hardware register layout. Callers use these macros to set, clear, poll, or decode DPCS PHY/PCS/PMA state without hardcoding bit positions. The lane-prefixed duplication indicates per-lane register programming for high-speed display/PHY control paths.

Risks and maintenance notes:

- The chunk is highly repetitive and likely generated; manual edits are risky because lane 1/2/3 fields must stay bit-identical where the hardware layout matches.
- Many `RESERVED_*` masks are present. Driver code should avoid writing arbitrary values into reserved fields unless paired with documented read-modify-write behavior.
- Several override-enable/value pairs appear adjacent, for example `*_OVRD_VAL` and `*_OVRD_EN`; mixing these up can force incorrect PHY/PCS behavior.
- IRQ status, clear, and mask registers use similar names. Code must distinguish status bits from clear bits and mask bits.
- Values are suffixed with `L`; consumers should avoid assumptions about signedness/width beyond the visible 16-bit masks.
- Because this is only a mid-file chunk, include guards, register address definitions, and any generation metadata cannot be verified here.

Study notes: focus on naming structure. `DPCSSYS_CR3` is the block prefix, `RAWLANE{n}` scopes the lane, `DIG_{PCS_XF,PMA_XF,FSM,IRQ_CTL,TX_CTL,RX_CTL}` scopes the sub-block, and the suffix names the register and field. For hardware debugging, pair each `_MASK` with its matching `__SHIFT` and prefer read-modify-write helpers over literal constants.
