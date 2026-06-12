# Chunk Research: chunk_539149cf3370_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 19129-21546

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header used by AMDGPU display code. It contains C preprocessor `#define` constants for bitfield shifts and masks. There are no functions, structs, enums, includes, or executable statements in this requested range.

The range starts inside the `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_IDF_CODE_0` field group, then finishes the visible lane 2 DCC/signal-detect/firmware configuration groups. It covers the full visible `RAWAONLANE3` mask set, the full visible generic `RAWAONLANEX` mask set, and then a large `SUPX` supervisor block covering reference clocks, MPLL A/B overrides and ASIC inputs, analog bandgap/prescaler/MPLL controls, MPLL power-control fields, clock/reset timing, RTUNE fields, and part of the digital-to-analog MPLLB override-output register. The range ends before all masks for `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0` are visible.

## APIs And Data Defined

- The API surface is a set of compile-time constants named like `DPCSSYS_CR0_<BLOCK>__<FIELD>__SHIFT` and `DPCSSYS_CR0_<BLOCK>__<FIELD>_MASK`.
- The chunk contains 2,103 `#define` lines and 315 visible register-group comment markers.
- Shift constants encode field bit positions, commonly as small hex literals such as `0x0`, `0x8`, `0xa`, or `0xf`.
- Mask constants encode the field width and position inside mostly 16-bit hardware registers, usually with `L`-suffixed hex literals such as `0x000000FFL`, `0x000003FFL`, `0x0000FC00L`, or `0x00008000L`.
- Many groups define both useful fields and explicit `RESERVED_*` fields. Consumers should normally write only named non-reserved fields and preserve reserved bits through read/modify/write helpers.
- Lane 2 coverage is only the tail of the lane: RX DCC calibration code fields (`ICM`, `IDF`, `QCM`, `QDF`, channels 0/1), TX DCC bank address/data/control, MPLL bandgap state delay controls, signal-detect override/input fields, firmware MM/adaptation/calibration config, lane transceiver-mode override/input, RX signal-detect filter config, and TX DCC config.
- Lane 3 coverage includes analog and receive-adaptation masks: AFE/CTLE offsets, IQ/FOM, DFE reference and VDAC offset fields, phase adjust fields, coarse MPLLA/B tune, initial power-up status, RX adaptation status and DFE taps, fast calibration flags, common calibration status, TX/RX disable overrides, LOS and signal-detect controls, RX PMA overrides, RX sigdet calibration/code fields, VREF/calibration code fields, RX/TX DCC controls, firmware configuration, and lane mode controls.
- `RAWAONLANEX` repeats the lane-style API with a generic lane prefix. Its field layout mirrors the lane 3 family for code that can target an abstract lane register window instead of a numbered lane.
- `SUPX_DIG` coverage includes IDCODE, reference-clock override, MPLLA/MPLLB divider and HDMI clock override inputs, MPLLA/MPLLB override inputs, SSC peak/stepsize/frac-N fields, charge-pump override fields, supervisor/prescaler/level override fields, ASIC-input mirrors, bandgap input, MPLL charge-pump ASIC inputs, MPLL power-control override/status/timer/calibration/DAC fields, clock/reset power-up timing fields, RTUNE config/status/set/stat counters, and MPLLA/MPLLB analog override-output fields.
- `SUPX_ANA` coverage includes prescaler, RTUNE analog controls, bandgap controls, analog test bus selection, MPLLA/MPLLB misc/override/ATB/control/reserved fields, and mirrored MPLL A/B analog control families.

## Control Flow

There is no direct runtime control flow in this chunk. The constants are consumed by token-pasting register helpers and register tables in display driver code.

The typical consuming flow is:

1. A DPCS user includes `dpcs_4_2_0_offset.h` for indexed register addresses and this file for matching field shifts/masks.
2. Code builds register accessors from symbolic register names such as `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG` and field names such as `RX_CAL_EN`.
3. Helper macros combine a current register value with `*_MASK` and `*__SHIFT` to extract, insert, or update individual fields.
4. MMIO or indirect DPCS register helpers perform the actual read/write against hardware.

This chunk influences control flow only indirectly. If a mask or shift is wrong, later code can branch on incorrect status bits, wait on the wrong done/lock field, program the wrong override enable, or calibrate PLL/lane state with the wrong field value.

## State And Data Effects

- The chunk itself has no mutable C state and performs no reads or writes.
- Its constants describe mutable hardware state owned by the DPCS PHY/display subsystem.
- Lane-level fields affect RX adaptation, DFE calibration, DCC calibration, signal detection, lane power-up status, transceiver mode selection, TX/RX disable overrides, VREF generation, and firmware-controlled calibration/configuration.
- Supervisor-level fields affect reference-clock enable/range/source selection, bandgap and prescaler behavior, MPLLA/MPLLB divider and HDMI-clock controls, PLL enable/reset/calibration/standby/fractional-N/SSC settings, charge-pump tuning, RTUNE calibration timing/status/results, clock/reset power-up timing, and analog override outputs.
- `*_OVRD_*` fields are especially stateful: many groups pair an override value with an override enable bit, so setting only one side can leave the hardware using ASIC-driven state or force an unintended value.
- `*_STAT`, `*_DONE`, `*_LOCK`, `*_OUT`, and `*_ASIC_IN` fields are likely readback/status mirrors; writing through the wrong accessor or without preserving reserved bits risks corrupting adjacent control fields if the register is writable.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs/dpcs_4_2_0_offset.h` and this `dpcs/dpcs_4_2_0_sh_mask.h` header.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; it supplies indexed register names such as `ixDPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG`, while this chunk supplies field-level masks and shifts.
- Register access depends on AMD display helper infrastructure included near the same consumer, notably `reg_helper.h` and the generated register macro patterns used throughout DCN resource and PHY/DPCS code.
- Nearby generated variants such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dpcs_3_1_4_sh_mask.h` expose similar fields for related ASIC revisions, but their mask widths and reserved-field coverage are not guaranteed to be interchangeable.
- The authoritative hardware semantics come from the ASIC register database or generator that produced this header; this file only exposes field names, shifts, and masks.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A single incorrect shift or mask can silently program the wrong bitfield in PHY or PLL hardware.
- This chunk begins in the middle of a field group. Lines 19129-19131 are the tail of `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_IDF_CODE_0`; its group comment and first shift are in the previous chunk.
- This chunk ends in the middle of `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0`. Masks for `MPLLB_RST`, `MPLLB_CAL`, `MPLLB_DIV5_CLK_EN`, `MPLLB_DIV10_CLK_EN`, `MPLLB_FBCLK_EN`, `MPLLB_GEARSHIFT_EN`, `MPLLB_STANDBY`, and `OVRD_SEL` continue after line 21546.
- Lane 3 and lane X blocks are highly repetitive. Copy/paste or generator drift can compile cleanly while mapping a numbered-lane field into the generic-lane namespace or vice versa.
- Many fields use low 16 bits with reserved upper regions. Consumers must preserve reserved bits unless the hardware programming guide says otherwise.
- Several fields are paired value/enable controls, for example signal-detect overrides, TX/RX disable overrides, PLL clock/reset/calibration overrides, and reference-clock overrides. Updating one without the other can leave no effect or force unintended hardware behavior.
- Status and control fields share naming families across MPLLA and MPLLB. A/B symmetry is intentional, but using an A mask with a B register, or the reverse, is a plausible token-paste error if register-list macros are edited manually.
- `RESERVED_*` macros are part of the generated surface. Deleting them may break consumers that use full-register field lists or generated validation, even if normal driver code does not intentionally set reserved bits.

## Unresolved Cross-Chunk References

- The beginning of the lane 2 field group visible at line 19129 is before this chunk.
- The remainder of `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0` and later DPCS 4.2.0 masks are after line 21546.
- The matching register offsets and any base/indirect addressing rules are outside this chunk in `dpcs_4_2_0_offset.h` and the DPCS access helpers.
- The consuming code paths that decide when to program lane adaptation, DCC calibration, RTUNE, MPLL, bandgap, and clock/reset fields are outside this header.
- Hardware reset values, read/write permissions, side effects, and sequencing requirements are not present in this generated mask header.
