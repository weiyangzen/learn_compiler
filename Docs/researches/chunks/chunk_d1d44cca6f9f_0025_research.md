# Chunk Research: chunk_d1d44cca6f9f_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 59017-61689

## Scope

This chunk is a middle slice of the generated NBIO 6.1 shift/mask header for AMD GPU register fields. It contains C preprocessor constants only: register-field `__SHIFT` and `_MASK` macros for DWC E12MP PHY X4 namespace registers under `DWC_E12MP_PHY_X4_NS_X4_0`.

The range begins inside the field definitions for `RAWCMNX_DIG_MEM_CMN4_B0_R18`, continues through a large block of raw common-memory data registers for `CMN4`, `CMN5`, and `CMN6`, then transitions into common digital control/MPLL override fields, lane PCS transmit/receive handshake fields, lane FSM status/fast-control fields, and AON analog calibration/tuning fields. It ends inside `RAWLANEX_DIG_AON_RTUNE_TXUP_VAL`.

There are no functions, structs, enums, includes, or include guards in this requested range. The visible content has 1,883 `#define` lines and 790 register comment markers; many register definitions are complete three-line groups of one comment plus two macros, but the start and end are both cut through neighboring register groups.

## APIs And Data Defined

- The chunk defines public macro constants consumed by AMDGPU/NBIO register access code and generated register tables.
- Macro names follow the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The raw common-memory register families `RAWCMNX_DIG_MEM_CMN4_B*_R*`, `RAWCMNX_DIG_MEM_CMN5_B*_R*`, and `RAWCMNX_DIG_MEM_CMN6_B*_R*` expose a single 16-bit `DATA` field with shift `0x0` and mask `0xFFFFL`.
- The visible memory-register span starts with the tail of `CMN4_B0_R18`, then covers `CMN4_B0_R19` through all of `CMN4_B7_R31`, all of `CMN5_B0_R0` through `CMN5_B7_R31`, and `CMN6_B0_R0` through `CMN6_B6_R31`.
- Common digital control registers include `RAWCMNX_DIG_CMN_CTL` with `PHY_FUNC_RST`, plus MPLLA/MPLLB bandwidth and spread-spectrum override inputs such as `MPLLA_BW_OVRD_IN`, `MPLLA_SSC_CTL_OVRD_IN`, `MPLLA_SSC_EN_OVRD_IN`, and matching `MPLLB_*` definitions.
- Lane PCS transmit definitions include `RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`, `_OVRD_IN_1`, `_PCS_IN`, `_OVRD_OUT`, and `_PCS_OUT`, with fields for reset/request overrides, power state, low-power detect, width, rate, MPLL selection/enables, master MPLL state, detect-RX request/result, boost settings, acknowledge, and output enable control.
- Lane PCS receive definitions include `RAWLANEX_DIG_PCS_XF_RX_OVRD_IN` through `_OVRD_IN_3`, `_PCS_IN` through `_PCS_IN_4`, `_OVRD_OUT`, `_PCS_OUT`, adaptation acknowledge/FOM, directed TX pre/main/post values, and lane-number fields.
- Lane FSM definitions include `RAWLANEX_DIG_FSM_FSM_OVRD_CTL`, memory address and status monitors, fast-step controls for RX startup/adapt/calibration and TX/RX state transitions, and `FSM_CMNCAL_STATUS`.
- AON definitions cover analog offset/tuning fields: AFE attenuator/CTLE/VGA IDAC offsets, DFE summer/phase/data/bypass/error offsets, RX phase adjust, MPLLA/MPLLB coarse tune, and RX/TX termination tuning values.
- Reserved fields are explicitly represented as shift/mask macros, commonly using masks such as `0xFFFEL`, `0xFFFCL`, `0xFF00L`, `0xFC00L`, or `0xE000L`.

## Control Flow

This chunk has no runtime control flow. It contributes compile-time constants used by code that reads, writes, or updates NBIO DWC PHY registers.

The typical consuming flow is:

1. Driver code includes the generated NBIO 6.1 offset and shift/mask headers.
2. A register-access helper chooses a register offset macro from the matching offset header and a field macro from this header.
3. The helper shifts field values by `__SHIFT`, applies `_MASK`, and issues an MMIO or indirect register read/modify/write.
4. Hardware state changes in the DWC PHY common or lane block according to the selected field.

Because this file only supplies masks and shifts, all branching, sequencing, locking, polling, error handling, and register address construction are outside the chunk.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to affect hardware state in NBIO PHY common memory, common PLL control, lane PCS TX/RX handshake, lane FSM sequencing, adaptation/calibration status, and AON analog calibration/tuning registers.
- The `*_MEM_CMN*_*__DATA_MASK 0xFFFFL` fields describe full 16-bit raw data registers. Consumer code can therefore overwrite the complete register value when using these macros.
- The override-enable fields, such as `*_OVRD_EN`, `*_OVRD_VAL`, `MPLL*_BW_OVRD_EN`, `MPLL*_SSC_*_OVRD_EN`, and PCS reset/request override bits, likely gate whether software-provided values supersede hardware/PCS/FSM signals.
- Status and monitor fields such as `FSM_STATUS_MON`, `FSM_CMNCAL_STATUS`, PCS `ACK`, adaptation acknowledge, and FOM fields are read-oriented from the driver's perspective, but this chunk does not encode access direction.
- Reserved masks are present as named macros. Writing reserved bits is risky unless consumers explicitly preserve existing values or follow the hardware programming guide.

## Dependencies

- This header depends on the matching generated NBIO 6.1 offset definitions for actual register addresses, likely in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`.
- Consumers depend on AMDGPU register helpers and macros that compose offsets, shifts, and masks, such as read/write/update helpers in the AMD GPU driver tree.
- The macro namespace is tied to the DWC E12MP PHY X4 register map; adjacent chunks in this same header define earlier/later field macros for the same generated register family.
- The numeric semantics of fields such as `PSTATE`, `RATE`, `WIDTH`, `MPLL*_SSC_RANGE`, `FRACN_CTRL`, `RX_LOS_THRSHLD`, `RTUNE_*`, IDAC/VDAC offsets, and FSM fast controls depend on hardware documentation or generator metadata not present in this chunk.
- The raw memory rows and banks are meaningful only with the corresponding register offset map and hardware addressing scheme. This chunk supplies field layout, not bank/row register addresses.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Any change to a shift or mask can silently corrupt MMIO field updates.
- Macro spelling is part of the API because AMDGPU register tables and field helpers often use token pasting. Renaming, abbreviating, or normalizing a generated name can break builds.
- The chunk starts at line 59017 with the `DATA_MASK` for `CMN4_B0_R18`; the comment and shift macro for that register are before the requested range.
- The chunk ends at line 61689 after the `RESERVED_15_10__SHIFT` for `AON_RTUNE_TXUP_VAL`; its value mask, reserved mask, and following register group are outside the requested range.
- Many raw memory registers intentionally repeat identical `DATA` field definitions. Duplicate masks and shifts are normal and should not be flagged as copy/paste errors by themselves.
- Reserved fields are visible and named. Generic field writers must avoid using reserved masks as ordinary writable fields unless the hardware contract explicitly allows it.
- Several register groups encode override value/enable pairs. Setting a value bit without its enable bit, or setting an enable without a valid value, may compile cleanly but produce incorrect PHY behavior.
- PCS/FSM fields represent hardware handshake and calibration state. Misusing masks for `ACK`, `REQ`, `RESET`, adaptation, or fast FSM controls could cause initialization hangs, link-training failures, or unstable PHY calibration.
- Since the file is generated, manual edits are high risk unless regenerated from the authoritative ASIC register database and compared against neighboring ASIC versions.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `RAWCMNX_DIG_MEM_CMN4_B0_R18` and earlier `CMN4_B0` rows.
- The following chunk contains the remaining masks for `RAWLANEX_DIG_AON_RTUNE_TXUP_VAL`, `RAWLANEX_DIG_AON_INIT_PWRUP_DONE`, and later lane/AON field definitions.
- The matching offset header is required to map each field macro here to an addressable register.
- The source generator or ASIC register database is not visible, so field access permissions, reset values, enumerated meanings, and legal programming sequences cannot be verified from this chunk alone.
- Runtime users of these macros are outside the requested source range; a full analysis needs cross-references in the AMDGPU NBIO/PHY initialization and register access code.
