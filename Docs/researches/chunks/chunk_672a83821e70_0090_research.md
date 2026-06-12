# Chunk Research: chunk_672a83821e70_0090

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 217218-219605

## Scope

This chunk is a generated shift/mask slice for DCN 3.2.0 C20 PHY CR4 lane and raw-lane registers. It contains only C preprocessor `#define` constants and register-name comments. There are no functions, structs, enums, inline helpers, conditionals, or executable statements.

The range starts inside `C20_PHY_CR4_LANEX_DIG_ANA_XF_TX_ANA_CREG02`: line 217218 is the `TX_ANA_ATB_TXSM__SHIFT` field, while the register comment and `TX_ANA_ATB_VCM__SHIFT` are immediately before the chunk. It then covers TX analog CREG tail fields, lane RX ASIC/override/power/calibration/adaptation/statistic/analog fields, and the beginning of raw-lane TX PCS/FW/IRQ fields. The chunk ends inside `C20_PHY_CR4_RAWLANEX_DIG_TX_IRQ_CTL_IRQ_MASK` after `LANE_XCVR_MODE_IRQ_MSK_MASK`; the reserved mask and following IRQ enable/status groups are outside this range.

Within the requested range there are 2,172 visible `#define` lines: 1,086 `__SHIFT` constants and 1,086 matching `_MASK` constants. The range has 217 visible register groups, dominated by `LANEX_DIG_RX`, `LANEX_DIG_ANA_XF_RX`, `LANEX_DIG_ASIC_RX`, and `RAWLANEX_DIG_TX` families.

## APIs And Data Defined

The public API surface is a large set of preprocessor symbols for 16-bit hardware register bitfield positions and masks:

- `REGISTER__FIELD__SHIFT` gives the field's least-significant bit position.
- `REGISTER__FIELD_MASK` gives the packed bit mask, usually with an `L` suffix.
- `RESERVED_*` fields document unused or reserved bit ranges and are part of the generated layout.

Major visible register families include:

- TX analog CREG tail and override fields: continuation of `TX_ANA_CREG02`, complete `TX_ANA_CREG03` through `TX_ANA_CREG05`, and `TX_ANA_CREG0_OVRD`/`TX_ANA_CREG1_OVRD`. These expose analog test bus, termination-code override, VREG/boost/bias, MPLLA/MPLLB clock enable override, pull-up/pull-down, slew-rate, and ring-control fields.
- RX ASIC interface override inputs and outputs: `ASIC_RX_OVRD_IN_0` through `_IN_4`, signal-detect, VCO, EQ override groups, miscellaneous override, later EQ override groups `_IN_5` through `_IN_11`, and `ASIC_RX_OVRD_OUT_0`. These include reset, invert, data enable, request, low-power detect, pstate, DFE bypass, rate, beacon, flyover, CDR/VCO, EQ tap, CTLE, AFE, and adaptation override-enable/value pairs.
- RX ASIC input/output state: `ASIC_RX_ASIC_IN_0` through `_IN_3`, `CDR_VCO_ASIC_IN`, `EQ_ASIC_IN_0` through `_IN_2`, and `ASIC_RX_ASIC_OUT_0`. These represent the non-override lane signals visible to or from the ASIC interface.
- RX power control and VCO calibration: pstate registers for `P0`, `P0S`, `P1`, and `P2`, power-up timing, RX control/status, VCO calibration controls/timing/status, LBERT control/error, CDR control/status, DPLL frequency and bounds.
- RX adaptation and statistics: `RX_ADPTCTL_ADPT_CFG_*`, reset, fast flags, SSM configuration/final-code, slicer/DFE/DCC offset fields, RX statistic match/control/sample/count/shadow registers, IQ correction reset/config/status.
- RX analog transfer fields: `ANA_XF_RX_CTL_OVRD_OUT`, power override outputs, signal-detect calibration, VCO override outputs, RX calibration, VDAC/rtrim/DAC controls, AFE override inputs, scope/slicer/IQ/IQC controls, loopback, AFE update, sample selection, termination-code override, RX status input/output, and RX analog `CREG00` through `CREG11` plus CREG override words.
- Raw-lane TX PCS and firmware transfer fields: lane override/input, PCS override input/output, PCS context configuration, firmware override/input/output, lane number, reset-return request, and TX IRQ mask fields.

The chunk includes many paired override-value and override-enable fields. Examples include RX ASIC overrides such as `RESET`/`RESET_OVRD_EN`, pstate/rate/LPD overrides, signal-detect/VCO/EQ override groups, raw TX PCS override groups, and TX firmware override groups. Consumers must write the value and corresponding enable bit consistently for overrides to take effect.

## Control Flow

There is no direct runtime control flow in this chunk. The generated constants affect control flow only through code that includes this header, combines these masks and shifts with register offsets from `dcn_3_2_0_offset.h`, and performs MMIO read/modify/write operations.

The usual consuming flow is:

1. A DCN 3.2 or amdgpu source file includes `dcn_3_2_0_offset.h` and this `dcn_3_2_0_sh_mask.h` header.
2. Register-table macros or access helpers paste register and field names into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` symbols.
3. Driver code builds or extracts field values using the generated masks and shifts, commonly preserving unrelated and reserved bits with read-modify-write.
4. The resulting MMIO accesses configure or observe C20 PHY CR4 lane RX/TX power, analog, calibration, adaptation, PCS, firmware-handshake, and IRQ state.

A bad constant can therefore redirect later driver behavior without adding any local branch or call in this header: the compile-time symbol still resolves, but the hardware bit being read or written changes.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe packed hardware register state that other code may read or modify.

Hardware state represented by this chunk includes:

- TX analog test bus, termination, VREG, boost, clock-enable, pull-up/pull-down, bias, and CREG override state.
- RX lane reset, invert, data-enable, request, low-power, pstate, rate, beacon, DFE bypass, CDR/VCO, signal-detect, EQ/CTLE/tap, AFE, IQ/IQC, slicer, DCC, loopback, and termination state.
- RX power-state enables, clocks, analog/cdr/eq/pstate readiness, RX power-up timing, VCO calibration control/status, DPLL frequency bounds, LBERT and statistic counters.
- RX adaptation controller configuration, reset, fast flags, SSM state, match/stat/sample/count controls, and shadowed statistic values.
- Raw TX PCS and firmware handshakes, including reset/request/ack, pstate/rate/LPD, MPLL selection/enable, master MPLLA/MPLLB state, clock/lane deskew, context select/configuration, and TX interrupt masks.

Names ending in `STATUS`, `STAT`, `OUT`, `ASIC_OUT`, `ACK`, `DONE`, `ERR`, `CNT`, `STATE`, or `RESULT` are likely status/readback fields by convention. Names with `OVRD`, `CFG`, `CTL`, `EN`, `RESET`, `REQ`, `PSTATE`, `RATE`, or `MASK` are likely control fields. This chunk does not encode access permissions or reset values, so read/write direction must be confirmed in register documentation or consuming driver code.

## Dependencies

- Direct includes of `dcn_3_2_0_sh_mask.h` are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`.
- The matching register-address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`; this chunk supplies field layout but not offsets or base indexes.
- Register access depends on AMD display/amdgpu MMIO helper macros and register-table initializers outside this chunk. The field symbols are typically consumed by token-pasting macros rather than by direct function calls.
- The constants are part of a generated ASIC register contract. The authoritative source is likely an external register database or generator, not this header alone.
- Neighbor chunks in the same source file provide the missing start of `C20_PHY_CR4_LANEX_DIG_ANA_XF_TX_ANA_CREG02`, earlier C20 PHY CR4 TX analog fields, the final reserved mask for `TX_IRQ_CTL_IRQ_MASK`, and later raw-lane TX IRQ enable/status fields.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A one-bit shift or mask error can corrupt an adjacent packed field while the code still compiles.
- Every visible field should keep its generated `__SHIFT` and `_MASK` pair. This chunk's equal counts indicate all fields visible in the range are paired locally, but the first and last register groups are still incomplete as register groups because of chunk boundaries.
- Reserved masks must be preserved. Even though reserved fields are not semantic controls, they document packed register layout and help read-modify-write consumers avoid touching undefined bits.
- Override-value and override-enable fields are easy to confuse. Setting an override value without the enable bit may do nothing; setting an enable bit with the wrong value may force an unsafe PHY state.
- Repeated names across pstate `P0`/`P0S`/`P1`/`P2`, RX/TX, EQ override groups, CREG words, and MPLLA/MPLLB state make copy/paste mistakes compile cleanly while targeting the wrong state machine or signal path.
- The prefix `LANEX` indicates a generic or replicated lane view, while `RAWLANEX` indicates raw-lane TX-side controls. Consumers should not assume these macros are interchangeable with lane-specific `LANE0`/`LANE1` macros elsewhere in the file without checking the offset map.
- Several fields look like active-low or polarity-sensitive controls by name, such as `*_ENB`, `*_MODE_N`, and `*_BYPASS`. The mask/shift header does not provide polarity semantics beyond the generated field name.
- Chunk-local tools must not infer whole-file completeness from this slice. The include guard, offsets, access permissions, reset values, and sequencing constraints are all outside the requested line range.

## Unresolved Cross-Chunk References

- The start of `C20_PHY_CR4_LANEX_DIG_ANA_XF_TX_ANA_CREG02` is outside this range. Lines immediately before 217218 define the register comment and `TX_ANA_ATB_VCM__SHIFT`; the matching `TX_ANA_ATB_VCM_MASK` is visible at line 217233 inside this chunk.
- The continuation of `C20_PHY_CR4_RAWLANEX_DIG_TX_IRQ_CTL_IRQ_MASK` is outside this range. Line 219606 defines `RESERVED_15_8_MASK`, followed by `TX_IRQ_CTL_IRQ_EN_FLAGS` and later TX IRQ status/clear groups.
- Absolute register addresses and base indexes require the companion `dcn_3_2_0_offset.h` file and DCN register-base helpers.
- Read/write permissions, reset defaults, side effects, and required programming order for these PHY fields are not encoded here; they require consuming driver code or external hardware documentation.
- Other chunks define adjacent C20 PHY CR4 common, lane, and raw-lane fields. This chunk alone cannot prove whether CR4 fields mirror CR0-CR3 or whether any CR4-specific wiring differences exist.
