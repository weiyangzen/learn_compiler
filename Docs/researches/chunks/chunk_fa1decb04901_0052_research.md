# Chunk Research: chunk_fa1decb04901_0052

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 124827-127237

## Scope

This chunk is a generated shift/mask slice for DCN 3.2.0 C20 PHY CR2 registers. It contains only C preprocessor `#define` constants and register-name comments. There are no functions, structs, enums, inline helpers, conditionals, or executable statements.

The range starts inside the tail of `C20_PHY_CR2_RAWCMN_DIG_CMN_CTL`: line 124827 is only the `RESERVED_15_1_MASK`, while the register comment, `PHY_FUNC_RST` shift/mask, and reserved shift are immediately before the chunk. It then covers most of the `C20_PHY_CR2_RAWCMN_DIG_*` common/raw-common field definitions, the beginning of `C20_PHY_CR2_LANE0_DIG_*` lane-0 TX/RX field definitions, and ends inside `C20_PHY_CR2_LANE0_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_2` after `FREG_TUNE_START_VAL_MASK`.

Within the requested range there are 2,166 visible `#define` lines and 245 visible register-comment lines. The constants define 16-bit field shifts and masks using the generated convention:

- `REGISTER__FIELD__SHIFT` gives the starting bit position.
- `REGISTER__FIELD_MASK` gives the bit mask, usually with an `L` suffix.
- `RESERVED_*` fields document unused bit regions and should generally be preserved by read-modify-write consumers.

## APIs And Data Defined

The public API surface is a large set of preprocessor symbols for bitfield encoding and decoding. These names are consumed by AMD display and amdgpu register-access macros through token pasting against the matching DCN 3.2.0 offset header.

Major visible register families include:

- Raw-common digital control: `CMN_CLK_GATE_CTL`, `CMN_CTL_1`, `MPLL_CONFIG`, ATE ALU control/address/data/flags/accumulator, `MPLL_IN`, firmware/static/config status, common status, MPLL async clock override, MPLL recalibration-bank override, fractional update controls, config version, CTLE offset configs, CREG access, context restore request, context select override, supervisor context configuration, and MPLLA/MPLLB context configuration.
- MPLLA/MPLLB programming fields: multiplier, dividers, word clock division, bandwidth thresholds, CP/V2I controls, SSC peak/step fields, reference-clock divider, fraction enable, fractional denominator/quotient/remainder, HDMI divider fields, tune controls, tune banks, tune done, recalibration selection, and recalibration-in-progress status.
- AON common control/status: SRAM power gate and boot/bypass controls, firmware versions, raw version, SRAM EOF/BOC/record-address fields, supervisor clock/power/request overrides, APB timeout and DMA arbitration lock control, metadata location, firmware stop/ack/request signals, PMA recal bank selection, common-calibration MPLL/RTUNE status, and RTUNE values for eight slots across RX, TXDN, and TXAVG.
- Lane 0 ASIC interface and overrides: lane mode, TX and RX override input/output groups, TX/RX ASIC input and output groups, signal detect, CDR/VCO, equalizer override and ASIC EQ fields, miscellaneous override enables, pstate override, flyover, DFE/AFE/CTLE/tap settings, IQ settings, and adaptation/valid status fields.
- Lane 0 TX power/control/status: TX pstate definitions for `P0`, `P0S`, `P1`, and `P2`, TX power-up timing registers, TX control and power-state status, DCC differential/common IDAC offsets, DCC FSM status, statistic/sample counters, calibration comparator clock control, stat stop, TX clock align controls/status, LBERT controls/patterns, TX level calculation status, and TX FIFO bypass.
- Lane 0 TX analog transfer (`ANA_XF_TX`) fields: TX analog override outputs, termination-code overrides, DCC enable/config/calibration controls, static equalization override/output fields, TX analog CREG00-CREG05, and CREG override words.
- Lane 0 RX power/VCO-calibration start: RX pstate definitions for `P0`, `P0S`, `P1`, and `P2`, RX power-up timing, RX control/status, `RX_VCO_CAL_CTRL_0`, `RX_VCO_CAL_CTRL_1`, and the beginning of `RX_VCO_CAL_CTRL_2`.

The chunk includes many paired override-value and override-enable fields. Examples include common MPLL recalibration override fields, AON supervisor/power-gate override fields, lane TX/RX override inputs, analog TX override outputs, and DCC calibration override fields. Consumers must write both the value and enable bits correctly for an override to take effect.

## Control Flow

There is no direct runtime control flow in this chunk. The control flow appears in consumers that include this header, combine these masks/shifts with register offsets from `dcn_3_2_0_offset.h`, and perform MMIO read/modify/write operations.

The usual consuming flow is:

1. A DCN 3.2 or amdgpu source file includes `dcn_3_2_0_offset.h` and this `dcn_3_2_0_sh_mask.h` header.
2. Register-table macros or access helpers paste a symbolic register and field name into `mm<register>` or `REGISTER__FIELD_MASK`/`REGISTER__FIELD__SHIFT` symbols.
3. Drivers build bit values with mask/shift constants, commonly preserving reserved bits via read-modify-write.
4. The resulting writes configure PHY common state, PLL/MPLL state, AON firmware/SRAM/supervisor state, and lane 0 TX/RX power, calibration, analog, and equalization state.

The chunk therefore influences display behavior indirectly. A wrong mask or shift can cause later code to write the wrong field while still compiling cleanly.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware register state that other code may read or modify.

Hardware state represented by these fields includes:

- PHY common reset/clock gating and firmware configuration status.
- MPLLA/MPLLB calibration, spread-spectrum, fractional, divider, recalibration-bank, and HDMI-mode controls.
- ATE ALU test access state.
- AON SRAM boot/loading, firmware version metadata, APB timeout/arbitration, firmware stop/request/ack handshake, and always-on supervisor/power-gate controls.
- RTUNE and common calibration status/value state.
- Lane 0 TX power-state enables, resets, clocks, DCC, termination, analog CREG, equalization, FIFO, LBERT, and statistic state.
- Lane 0 RX power-state enables, clocks, CDR/deserializer/DFE, signal detect, VCO calibration, equalizer/CTLE/tap, and adaptation state.

Several fields are status-only by naming, such as `*_DONE`, `*_STATUS`, `*_STATE`, `*_OUT`, `*_ASIC_OUT`, `*_IN_RECAL`, `*_FW_VERSION_*`, and `*_RAW_VERSION`. Others are control/override fields and are likely writeable. This chunk cannot independently prove read/write permissions because it only exposes masks and shifts, not register access attributes.

## Dependencies

- Direct includes of `dcn_3_2_0_sh_mask.h` are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`.
- The matching offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`; this chunk provides field layout, not register addresses.
- Register access depends on AMD display/amdgpu MMIO helpers and token-pasting register table macros outside this chunk.
- These masks are part of a generated ASIC contract. The authoritative source is likely an external register database or generator, not this header by itself.
- Neighbor chunks in the same file provide the immediately preceding `C20_PHY_CR2_SUP_DIG_ANA_XF_MPLLB_*` fields, the missing start of `C20_PHY_CR2_RAWCMN_DIG_CMN_CTL`, and the continuation of RX VCO calibration fields after this range.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A single incorrect shift or mask can silently corrupt unrelated hardware bits because most fields share packed 16-bit registers.
- `*_OVRD_VAL` and `*_OVRD_EN` fields must not be confused. Setting only a value without the matching enable generally leaves hardware-controlled behavior active; setting enable with the wrong value can force unsafe PHY states.
- Reserved masks are part of the generated layout. Consumers should preserve reserved bits unless hardware documentation explicitly says otherwise.
- Many blocks are repeated with similar names, especially MPLLA/MPLLB, TX/RX, pstate `P0`/`P0S`/`P1`/`P2`, and EQ override groups. Copy/paste or search/replace errors can compile while targeting the wrong PLL, pstate, or signal path.
- The range exposes only `LANE0`. Similar lane instances may appear elsewhere, so lane-specific macros should not be treated as generic unless a consumer deliberately aliases them.
- There are visible naming irregularities that should be treated cautiously because generated consumers may depend on the exact spelling. Notable examples include `C20_PHY_CR2_LANE0_DIG_RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN_*` inside a `P2` register and the `C20_PHY_CR2_LANE0_DIG_TX_LBERT_PAT1_3__EXT_PAT_47_32_MASK` field name. These may be generator/database artifacts, but renaming them would break macro users.
- The chunk starts and ends mid-register-definition, so chunk-local completeness checks will report false mismatches unless they account for neighboring chunks.

## Unresolved Cross-Chunk References

- The start of `C20_PHY_CR2_RAWCMN_DIG_CMN_CTL` is outside this range. Lines immediately before 124827 define the register comment, `PHY_FUNC_RST` shift/mask, and `RESERVED_15_1__SHIFT`.
- The continuation of `C20_PHY_CR2_LANE0_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_2` is outside this range. Lines after 127237 define at least `FREG_TUNE_CAL_STEPS_MASK`, `SKIP_RX_VCO_FREQ_TUNE_CAL_MASK`, and `SKIP_RX_VCO_CAL_MASK`, followed by RX VCO calibration timing/status registers.
- Absolute register addresses, base indexes, and instance layout are unresolved here and require `dcn_3_2_0_offset.h` plus the display register-base helpers.
- Read/write semantics, reset values, and sequencing constraints for these PHY registers are not encoded in this chunk; they must be inferred from driver code or external hardware documentation.
- Other chunks likely define equivalent C20 PHY CR0/CR1 or lane 1+ fields. This chunk alone cannot establish whether lane 0 values are cloned, remapped, or uniquely wired for this ASIC.
