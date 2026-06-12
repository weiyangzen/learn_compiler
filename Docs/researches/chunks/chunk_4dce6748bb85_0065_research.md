# Chunk Research: chunk_4dce6748bb85_0065

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 156458-158887

## Scope

This chunk is a generated AMD DCN 3.2.0 register shift/mask header slice. It contains C preprocessor constants only: `...__SHIFT` bit offsets and paired `..._MASK` bit masks for C20 PHY CR3 indirect/common digital registers. There are no functions, structs, enums, include directives, executable statements, or runtime storage definitions in this range.

The range contains 2,157 `#define` lines: 1,078 `__SHIFT` constants and 1,079 `_MASK` constants. The one-extra mask count comes from the first visible line being the final mask for `C20_PHY_CR3_SUP_DIG_REFCLK_OVRD_IN_0`, whose comment and shift definitions are in the previous chunk. The chunk contains 273 register-comment groups and ends inside `C20_PHY_CR3_RAWCMN_DIG_AON_SUP_CTL_1`; the following APB/status definitions are outside the requested range.

## APIs And Data Defined

The public API surface is the generated macro convention used by AMD register helpers:

- `REGISTER__FIELD__SHIFT` gives the bit position of `FIELD` within `REGISTER`.
- `REGISTER__FIELD_MASK` gives the raw mask for that field, usually a 16-bit literal in this C20 PHY region.
- Comment lines such as `//C20_PHY_CR3_SUP_DIG_MPLLA_OVRD_IN_0` group field macros by register but do not define C symbols.

Major macro families in this chunk:

- Supervisor digital reference, divider, HDMI, and PLL override inputs: `REFCLK_OVRD_IN_1`, `MPLLA_DIV_CLK_OVRD_IN`, `MPLLB_DIV_CLK_OVRD_IN`, `HDMI_OVRD_IN`, `MPLLA_OVRD_IN_*`, `MPLLB_OVRD_IN_*`, `MPLLB_VCO_OVRD_IN_*`, and MPLLA/MPLLB SSC override registers. These define override values and corresponding `*_OVRD_EN` bits for reference selection, clock detection, divider multipliers, HDMI mode/dividers, PLL enable/divider values, bandwidth controls, fractional/SSC configuration, and VCO charge-pump/frequency fields.
- Supervisor digital override, ASIC input, output, and level groups: `SUP_OVRD_IN_*`, `SUP_OVRD_OUT`, `LVL_OVRD_IN`, `MPLLA_ASIC_IN_*`, `MPLLB_ASIC_IN_*`, `ASIC_IN_*`, `ASIC_OUT_0`, `LVL_ASIC_IN`, and `SUP_OVRD_MISC`. These expose PMA/PCS power controls, reference-clock controls, isolation and reset controls, firmware clock requests, calibration bypass inputs, TX termination offsets, and readback/status fields.
- RTUNE and clock/reset timing groups: `RTUNE_CONFIG`, `RTUNE_STAT`, `RTUNE_*_SET_VAL`, `RTUNE_*_STAT`, `RTUNE_TX_TERM_CODE_*`, `RTUNE_FAST_FLAGS`, and `CLK_RST_*` registers. These define calibration control/status, RX/TX termination values, fast flag state, and bandgap/reference-clock power-up timing/state fields.
- MPLLA and MPLLB power-control/calibration groups: `MPLLA_MPLL_PWR_CTL_*` and `MPLLB_UPLL_PWR_CTL_*` families. These define calibration control bits, calibration state/status, PLL power-up timers, FSM configuration values, tune values, skip-calibration selection, analog DAC/status readbacks, and SSC readback/config registers.
- Analog transfer/status and analog override outputs: `ANA_XF_STAT_*`, `ANA_XF_MPLLA_STAT_OUT`, `ANA_XF_MPLLB_STAT_OUT`, `ANA_XF_BG_OVRD_OUT`, `ANA_XF_REF_OVRD_OUT`, `ANA_XF_SUP_VREF_CTL`, `ANA_XF_MPLLA_OVRD_OUT_*`, `ANA_XF_MPLLB_OVRD_OUT_*`, `ANA_XF_*_PMIX_OVRD_OUT_*`, `ANA_XF_RTUNE_OVRD_OUT`, `ANA_XF_SUP_OVRD_OUT`, and `ANA_XF_MPLLA_TUNE_OVRD_OUT_0`. These expose transfer-layer state for analog clock, bandgap, reference, PLL, RTUNE, PMIX, and supervisor override signals.
- Analog CREG field maps: `ANA_XF_SUP_ANA_CREG00` through `03`, `MPLLA_ANA_CREG00` through `05`, and `MPLLB_ANA_CREG00` through `07`, plus CREG override selectors. These cover fine analog control fields such as bandgap/reference tuning, MPLL charge-pump, VCO, PMIX, frequency, multiplier, divider, SSC, fractional, and calibration-related fields.
- Raw common digital control/status and context groups: `RAWCMN_DIG_CMN_CTL`, clock gate and common control registers, ATE ALU controls, `MPLL_IN`, firmware/static/config status, async/recal/frac-update controls, CTLE offset configuration, CREG access control, context reset/select overrides, supervisor context configuration, and MPLLA/MPLLB context configuration banks.
- Always-on tuning, power-gating, supervisor, RTUNE, SRAM, firmware-version, and stop-control groups: `RAWCMN_DIG_AON_*` registers define SRAM power-gate enables, MPLLA/MPLLB tune control/banks/done, recalibration controls, power-gate overrides/readbacks, always-on supervisor overrides/inputs/outputs, PMA recal-bank selection, common calibration status, RTUNE values for banks 0-7, SRAM boot/load/init controls, firmware/raw version values, RTUNE recalibration flags, SRAM address limits, and the beginning of supervisor stop/clock control.

## Control Flow

There is no direct software control flow in this chunk. Runtime sequencing is only implied by the field names and by how consumer code combines these macros with offset definitions and register-helper operations.

Important implied hardware flows visible in the field surface:

- Override flow: many registers pair a value field with an `*_OVRD_EN` bit. Consumer code must set the value and enable fields together for overrides such as reference clock selection, PMA/PCS power, resets, MPLL dividers, HDMI mode, VCO controls, RTUNE, SRAM, firmware stop request/acknowledge, and power-gating signals.
- PLL setup and calibration flow: MPLLA/MPLLB groups expose enable/divider/multiplier programming, bandwidth and SSC/fractional fields, calibration request/done/status fields, power-up timer configuration, FSM configuration, tune-bank selection, tune-done bits, and recalibration-bank selection.
- RTUNE flow: supervisor and always-on RTUNE registers expose calibration init/done/status, set values, status values, per-bank RX/TXDN/TXAVG calibration readbacks, and recalibration request bits.
- Context/recalibration flow: raw common context selectors and reset request controls expose bank selection, context override enables, lock/request bits, and per-PLL context configuration banks, implying a register-bank restore or recalibration context mechanism outside this header.
- SRAM/firmware flow: AON SRAM registers expose external-load done, bootload bypass, bypass mode, init done, EOF/BOC addresses, firmware version fields, and firmware stop request/ack override fields.

## State And Data Effects

This header slice has no direct side effects. It does not read or write registers by itself, allocate memory, mutate driver state, or impose locking.

The constants represent hardware state surfaces that become active when used by AMDGPU/DCN register access code:

- Reference clock, bandgap, PMA/PCS power, isolation, reset, firmware clock request, and clock-gating state.
- MPLLA/MPLLB enable, divider, multiplier, VCO, PMIX, charge-pump, bandwidth, SSC, fractional, tune, calibration, recalibration, and power FSM state.
- HDMI-specific MPLLB dividers and HDMI mode state.
- RTUNE RX/TX termination calibration control, setpoint, status, fast flags, and banked AON calibration readbacks.
- Analog transfer/readback state and analog CREG fields for supervisor, MPLLA, and MPLLB sub-blocks.
- Context-selection and context-configuration state for supervisor and PLL banks.
- AON SRAM boot/load/init state, firmware/raw version values, APB-adjacent supervisor stop/clock controls, and power-gating override/readback state.

Because these are generated register-field constants, correctness is bit-level. A wrong shift or mask would cause consumers to set, clear, or decode adjacent hardware bits.

## Dependencies

- Register addresses are not defined in this file slice. Consumers need the matching DCN 3.2.0 offset/address header, typically adjacent generated files such as `dcn_3_2_0_offset.h`, to pair these `C20_PHY_CR3_*` masks and shifts with register offsets.
- Runtime access depends on AMDGPU/DC display register helper macros and indirect PHY register access paths. This chunk supplies field metadata only; read/modify/write helpers, polling loops, and sequencing rules live elsewhere.
- The visible block belongs to the surrounding `c20_phy_cr3_rdpcspipecrind` address block, whose marker appears before this line range. Adjacent C20 PHY CR instances and lanes are outside this chunk and are needed to verify generated symmetry across CR0/CR1/CR2/CR3 or lane-specific blocks.
- Legal field values, reset values, read-only/write-only/write-one-to-clear behavior, required delays, and silicon restrictions are not encoded in the generated macro names.
- Several names overlap conceptually with earlier and later C20 PHY blocks. Call sites must include the DCN 3.2.0 header set consistently and must not mix offsets from another ASIC generation or another C20 PHY instance with these masks.

## Risks And Invariants

- Boundary risk: line 156458 is only `C20_PHY_CR3_SUP_DIG_REFCLK_OVRD_IN_0__RESERVED_15_14_MASK`. The register comment, shifts, and earlier masks for `REFCLK_OVRD_IN_0` are in the previous chunk.
- Boundary risk: the chunk stops after the masks for `C20_PHY_CR3_RAWCMN_DIG_AON_SUP_CTL_1`; the following `AON_APB_CFG_0`, `AON_APB_CFG_1`, and AON supervisor status fields begin after line 158887.
- This is generated hardware ABI data. Manual edits to values such as `0x8000L`, `0xFF00L`, `0xFC00L`, or full-width `0xFFFFL` masks can silently corrupt PHY programming.
- Most registers in this region are 16-bit-style fields, but consumers should still use the established register-helper types and not infer width solely from literal formatting.
- Reserved fields are explicitly represented in many registers. Generic writers must avoid composing arbitrary full-register values that modify reserved bits unless the hardware programming sequence requires it.
- Override fields often require both a value and an enable bit. Setting only the value field can be a no-op, while setting only the enable bit can force an unintended default or stale value.
- Status, control, request, and acknowledge fields share nearby generated names. Tooling that strips suffixes too aggressively could confuse `*_STAT`, `*_STATUS`, `*_DONE`, `*_ACK`, and `*_OVRD_EN` semantics.
- Field names containing `MASK` can produce double-suffixed macros such as `DIS_APB_TIMEOUT_MASK_MASK` immediately after this chunk; parsers should distinguish hardware field names from generated `_MASK` suffixes.
- Repeated MPLLA/MPLLB and AON bank families are highly regular. Any generated instance-number, bank-number, or PLL-letter mismatch would be hard to spot by inspection but could redirect calibration or tune state to the wrong bank.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `C20_PHY_CR3_SUP_DIG_REFCLK_OVRD_IN_0` and the `c20_phy_cr3_rdpcspipecrind` address-block marker are before line 156458.
- Previous chunk: earlier C20 PHY CR3 lane/pipe definitions and any CR3 IDCODE fields preceding `REFCLK_OVRD_IN_0` provide context for this supervisor/common register block.
- Next chunk: `C20_PHY_CR3_RAWCMN_DIG_AON_APB_CFG_0`, `AON_APB_CFG_1`, and subsequent AON supervisor status/configuration fields continue after line 158887.
- Adjacent chunks for other C20 PHY CR instances are needed to confirm whether CR3 mirrors CR0/CR1/CR2 naming and bit layouts or has instance-specific differences.
- The matching offset macros, generated register tables, and runtime users that program C20 PHY clocks, PLLs, RTUNE, SRAM, firmware stop, and power-gating sequences are outside this chunk.
