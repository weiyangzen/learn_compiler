# Chunk Research: chunk_46782b2534f7_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 95327-97759

## Scope

This chunk is a generated bitfield mask/shift slice for the DPCS 4.2.0 register map. It is C preprocessor data only: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts in the middle of the `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN` field list, continues through many complete `RAWLANE3` PCS/FSM/IRQ/PMA/TX/RX control blocks, then covers repeated `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` analog-on lane field definitions. It ends in the middle of the `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL` block.

The chunk contains 355 visible register-comment blocks, 1,035 visible `__SHIFT` defines, and 1,072 visible `_MASK` defines. The mismatch is expected for this line slice because both boundaries cut through register field groups.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- The constants describe 16-bit indexed DPCS fields. Masks are mostly `0x0000....L` values; shifts are small hex bit positions such as `0x0`, `0x8`, or `0xf`.
- Consumers pair these field constants with register-offset macros from `dpcs_4_2_0_offset.h`, whose corresponding names use the `ixDPCSSYS_CR4_*` prefix.
- `RAWLANE3` blocks in this range define PCS/XF override and status fields, RX equalization overrides, termination control, phase-2 calibration handshakes, FSM override/status/fast flags, IRQ status/clear/mask bits, PMA/XF override fields, TX/RX control status, ATE override inputs, and master MPLL loop fields.
- `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` blocks repeat a largely identical lane schema: AFE/CTLE IDAC offsets, RX adaptation values, DFE tap/reference/slicer/DCC calibration data, fast flags, common calibration status, TX/RX overrides, signal-detect controls, firmware config words, lane transceiver mode fields, and TX DCC config.
- The tail begins the same `RAWAONLANE3` analog-on schema, covering only the first few offset/reference registers before the chunk ends.

Representative field groups include:

- Override enable/value pairs such as `*_OVRD_VAL` and `*_OVRD_EN` for RX/TX resets, requests, data enable, signal detect, lane mode, and PMA/PCS controls.
- One-bit status and fast-path flags such as `FAST_RX_*`, `FAST_TX_*`, `RX_ADAPT_DONE`, `INIT_PWRUP_DONE`, `CMD_RDY`, IRQ flags, and clear bits.
- Multi-bit tuning or calibration fields such as `RX_EQ_DFE_TAP*`, `RX_EQ_CTLE_BOOST`, `RX_ADPT_ATT`, `RX_ADPT_VGA`, `RX_ADPT_CTLE`, `RX_DCC_CAL_*_CODE_*`, `MPLLA_COARSE_TUNE`, and `MPLLB_COARSE_TUNE`.
- Opaque full-register payload fields named `data`, `DATA`, `ADDR`, or `FW_*`, typically masking the whole low byte or whole 16-bit register.

## Control Flow

There is no runtime control flow in this chunk. The macros participate in control flow only when compiled into driver register access code.

Typical consuming flow:

1. DCN 3.1 resource or PHY-related code includes `dpcs_4_2_0_offset.h` and this matching `dpcs_4_2_0_sh_mask.h`.
2. Register table macros select an `ixDPCSSYS_CR4_*` register address and one or more `<register>__<field>_MASK` / `<register>__<field>__SHIFT` constants.
3. MMIO helper code reads or writes the indexed DPCS register, masking and shifting field values according to these constants.
4. Hardware state changes occur in the DPCS/PHY block, such as lane reset sequencing, RX adaptation, TX/RX termination, FSM control, interrupt handling, PMA overrides, signal-detect calibration, and DCC calibration.

Incorrect constants here can redirect otherwise correct driver logic to the wrong bit positions without changing C control flow.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for lane 3 digital PCS/FSM/PMA/IRQ/TX/RX controls and analog-on lane 0-3 calibration/status registers.
- Consumer writes can affect reset/request handshakes, RX/TX data enables, adaptation enables, equalization values, DFE tap values, phase calibration, lane transceiver mode, signal detect thresholds, DCC calibration bank access, MPLL state control, and interrupt mask/clear behavior.
- Consumer reads can observe FSM state, command readiness, calibration completion, lock status, fast flags, IRQ latches, adaptation figure-of-merit, RX signal-detect state, and lane calibration codes.
- Repeated `RAWAONLANE*` fields imply per-lane replicated hardware state. The same field layout across lanes must remain numerically consistent unless the ASIC register database intentionally diverges.

## Dependencies

- Direct include found in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which uses this generated DPCS 4.2.0 mask header for DCN 3.1 resource definitions.
- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; it supplies the `ixDPCSSYS_CR4_RAWLANE3_*` and `ixDPCSSYS_CR4_RAWAONLANE*_*` register addresses that these field masks qualify.
- Register access depends on AMD display/DC indexed-register helpers and register table macros outside this header. This chunk supplies only field layout constants, not accessors.
- Neighbor chunks in the same file define the start of `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN`, the remainder of `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL`, later `RAWAONLANE3` fields, and the include guard closure.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Changing a shift or mask can silently program the wrong DPCS bitfield.
- Mask and shift pairs must agree. A field mask should cover the bit range implied by its shift and field width; mismatches can truncate values or leak writes into reserved bits.
- Reserved fields are still defined with masks. Consumers should avoid treating `RESERVED_*` constants as writable feature fields unless hardware documentation explicitly requires it.
- The boundary at line 95327 is not a complete register definition: the early `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN` shift definitions are above this chunk.
- The boundary at line 97759 is not a complete register definition: `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL` masks are below this chunk.
- Repeated lane blocks invite copy/paste or generation drift. A wrong lane number in a macro name would compile but make token-pasting consumers address the wrong lane's field definitions.
- IRQ clear/status/mask registers use very similar field names with different register prefixes. Mixing `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MASK` constants would compile in many macro contexts but change interrupt behavior.
- Override value and override enable fields appear next to each other. Setting a value bit without the enable bit, or using an enable mask as a value mask, can produce confusing no-op or forced-hardware behavior.

## Unresolved Cross-Chunk References

- Lines before 95327 contain the `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_ATE_OVRD_IN` comment and initial shift definitions for reset/request and AFE adaptation fields.
- Lines after 97759 contain the masks for `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL` and the rest of the `RAWAONLANE3` analog-on lane schema.
- Offset values and indexed-register addressing are resolved only by `dpcs_4_2_0_offset.h`; this chunk cannot prove absolute register addresses by itself.
- Runtime semantics for each bitfield depend on hardware documentation and the DCN 3.1 DPCS/PHY programming sequences outside this generated header.
- The generator or ASIC register database that produced this header is not visible in the chunk, so intentional reserved ranges, aliases, and lane-to-lane differences cannot be validated locally.
