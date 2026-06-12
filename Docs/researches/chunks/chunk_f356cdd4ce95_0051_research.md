# Chunk Research: chunk_f356cdd4ce95_0051

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

Line range: 122389-124826

## Scope

This chunk is a generated AMD DCN 3.2 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, typedefs, inline helpers, or executable control flow. The visible API surface is the set of `#define` names ending in `__SHIFT` and `__MASK`, used by downstream register access code to pack, unpack, read, or write hardware bitfields.

The range contains 2,138 `#define` lines and three broad regions:

- Tail of `C20_PHY_CR1_RAWLANEAONX_DIG_RX_*` receiver/adaptation/signal-detect field masks.
- Complete-looking `C20_PHY_LANE0_PIPE1_UPCSLANE_PIPE_LPC_PHY_*` and `C20_PHY_LANE1_PIPE1_UPCSLANE_PIPE_LPC_PHY_*` PIPE1 lane field groups.
- Start and most of the `C20_PHY_CR2_SUP_DIG_*` supervisor/common PHY field groups, ending inside `C20_PHY_CR2_RAWCMN_DIG_CMN_CTL`.

## APIs And Macro Surface

All public symbols in this chunk are register bitfield constants. The naming convention is:

- `REGISTER__FIELD__SHIFT`: least-significant bit position for the field.
- `REGISTER__FIELD_MASK`: bit mask for the field in the register value.

The CR1 tail at lines 122389-122585 covers raw lane AON RX controls:

- `C20_PHY_CR1_RAWLANEAONX_DIG_RX_ADPT_CTL_2` through `_28`: full-width 16-bit `VAL` fields with `SHIFT 0x0` and `MASK 0xFFFFL`; `ADPT_CTL_1` is only represented by its trailing `VAL_MASK` at line 122389.
- `RX_IQ_MARGIN_RANGE`: split `MIN`/`MAX` byte fields.
- `RX_CDR_DETECTOR_CTL` and `RX_CDR_RECOVERY_TIME`: CDR detector enable/mode/adaptation disable and recovery timing fields.
- `RX_OVRD_IN_0`, `RX_OVRD_OUT_0`, and `RX_PMA_OVRD_OUT_0`: override value/enable pairs for RX disable, termination, signal detect, VREF, and PMA termination controls.
- `RX_SIGDET_EN_MASK_CTL` and `RX_SIGDET_FILT_CTL`: signal-detect mask/fitering counters and hold behavior.
- `RX_IN_0` and `RX_OUT_0`: raw RX input and output status/control field masks for disable, termination, signal detect, filter disable, and VREF master.

The PIPE1 lane blocks begin at address block comments:

- `c20_phy_lane0_pipe1_rdpcspipemsgbusind`, lines 122587-122874.
- `c20_phy_lane1_pipe1_rdpcspipemsgbusind`, lines 122875-123162.

Lane 0 and lane 1 expose the same macro schema with lane-numbered prefixes. The field groups cover:

- RX margining controls: `RX_MARGIN_CONTROL0/1` with start, voltage-or-timing selection, error/sample counter resets, destructive margining enable, offset, and direction.
- Elastic buffer and RX controls: `ELASTIC_BUFFER_CONTROL`, `RX_CONTROL0/1/3/4`.
- TX controls: `TX_CONTROL2` through `TX_CONTROL8`, plus HDP-specific `HDP_TX_CONTROL2/3/4/5/8`.
- Shared lane common control: `COMMON_CONTROL0`.
- Vendor/device register access windows: `C20_VDR_WR_ADDRESS_L/H`, `WR_DATA_L/H`, `RD_ADDRESS_L/H`, `RD_DATA_L/H`.
- Link/rate/width controls: `C20_VDR_CUSTOM_SERDES_RATE`, `C20_VDR_HDMI_RATE`, `VDR_CUSTOM_WIDTH`, and `C20_VDR_LFPS_CTRL`.
- VDR override controls: `VDR_OVRD`, pre/main/post overrides, secondary pre/main/post overrides, and HDP pre/main/post overrides.
- Recalibration and deskew controls: `C20_VDR_RECAL_BANK_SEL`, `RECAL_FORCE_EN`, `RECAL_SKIP_EN`, `DESKEW_EN`, and `RECAL_OVRD`.

The CR2 supervisor/common block starts at `c20_phy_cr2_rdpcspipecrind` on line 123163 and continues through line 124826. It includes:

- ID fields: `IDCODE_LO` and `IDCODE_HI`.
- Override inputs for refclk, MPLLA/MPLLB divider clocks, HDMI, MPLLA/MPLLB PLL controls, bandwidth controls, SSC controls, VCO controls, supervisor controls, level controls, term offsets, and MPLLB calibration.
- ASIC input mirrors for MPLLA/MPLLB, SSC, VCO, divider clocks, general ASIC in/out, level, and calibration state.
- RTUNE controls/status: `RTUNE_CONFIG`, `RTUNE_STAT`, set values, per-direction stats, TX term code registers, and fast flags.
- Clock/reset and power-up timing/status: `CLK_RST_BG_PWRUP_TIME_*`, `CLK_RST_REF_PWRUP_TIME_0`, and `CLK_RST_BG_STATE_STATUS`.
- MPLLA power/calibration/status/timing/tune/FSM/SSC groups under `MPLLA_MPLL_PWR_CTL_*` and `MPLLA_SSC_*`.
- MPLLB UPLL power/calibration/status/timing/DAC/SSC groups under `MPLLB_UPLL_PWR_CTL_*` and `MPLLB_SSC_*`.
- Analog transfer/status/override groups: `ANA_XF_STAT_*`, `ANA_XF_*_OVRD_OUT`, RTUNE/supervisor override outputs, MPLLA tune override outputs, supervisor analog CREGs, MPLLA analog CREGs, and MPLLB analog CREGs.

## Control Flow

There is no runtime control flow. The only ordering is declaration order in the header:

1. CR1 RX AON macros complete a previous register family.
2. Two PIPE1 lane address blocks define lane 0 then lane 1 with parallel field layouts.
3. CR2 pipe/common supervisor macros define broader PHY clock, PLL, RTUNE, power, and analog control/status fields.

Consumers impose behavior by combining these masks and shifts with register read/write helpers elsewhere. This chunk itself performs no validation and has no conditional compilation.

## State And Hardware Semantics

The state represented here is hardware register state, not C program state. Important state categories visible in this chunk:

- RX adaptation and CDR state: `ADPT_CTL_*`, IQ margin range, CDR detector enable/mode, recovery time, and adaptation disable fields.
- RX override state: value/enable pairs for forcing RX disable, termination, signal detect, filter behavior, VREF master, PMA termination, and VREF generation.
- Lane PIPE state: margining start/reset/configuration, elastic buffer depth/mode, RX/TX control, HDP TX controls, vendor register read/write windows, custom SERDES/HDMI rate, width, LFPS, VDR overrides, recalibration, and deskew.
- Supervisor PLL/clock state: refclk overrides, MPLLA/MPLLB divider clocks, HDMI PLL routing, MPLLA/MPLLB bandwidth, SSC, VCO, power-up timing, calibration, tune values, FSM configuration, and analog PLL CREG controls.
- RTUNE state: configuration, status, explicit RX/TX set values, observed stats, TX termination codes, and fast status flags.
- Analog interface state: analog status in/out, background/ref override outputs, VREF control, MPLLA/MPLLB override outputs, PMIX overrides, and analog CREG fields.

Most registers in this slice use 16-bit masks with `0xFFFFL` full-width fields or 16-bit subfields. PIPE lane LPC registers visibly use 8-bit masks such as `0xFFL`, `0x80L`, or `0xE0L` where the generated register appears byte-sized.

## Dependencies

Visible dependencies are naming and hardware-contract dependencies rather than C includes:

- These macros depend on the companion register address definitions, likely in a nearby DCN 3.2 offset/header file, to identify the actual MMIO/register offsets.
- Downstream AMDGPU/DCN register helpers depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling to compose register table macros or `REG_SET`/`REG_GET` style operations.
- The address block comments (`c20_phy_lane0_pipe1_rdpcspipemsgbusind`, `c20_phy_lane1_pipe1_rdpcspipemsgbusind`, `c20_phy_cr2_rdpcspipecrind`) indicate that external message-bus/indirect register access code must select the correct block before applying these masks.
- Lane 0 and lane 1 blocks are structurally duplicated. Any consumer that indexes lanes probably relies on equivalent field layouts across lane-numbered prefixes.

## Risks

- Boundary truncation risk: line 122389 contains only `C20_PHY_CR1_RAWLANEAONX_DIG_RX_ADPT_CTL_1__VAL_MASK`; the matching comment and `__VAL__SHIFT` are outside this chunk.
- Boundary truncation risk: `C20_PHY_CR2_RAWCMN_DIG_CMN_CTL` starts at line 124823, but this chunk ends after `PHY_FUNC_RST_MASK`; the `RESERVED_15_1_MASK` is expected to continue in the next chunk.
- Reserved fields are exposed as masks and shifts. Driver code should avoid writing meaningful values into reserved masks unless required by the hardware spec.
- Override registers commonly pair `*_OVRD_VAL` with `*_OVRD_EN`. Setting a value without its enable bit, or enabling an override with stale value bits, can produce silent hardware behavior changes.
- Similar macro names across lane 0/lane 1 and MPLLA/MPLLB create copy/paste risk. Misusing a lane-0 macro with a lane-1 address, or an MPLLA field with an MPLLB register, may compile but target the wrong hardware field.
- Full-width `VAL_MASK 0xFFFFL` adaptation and CREG fields provide no semantic limits at the C level. Range and reserved-bit constraints must come from the hardware programming sequence outside this header.
- Some generated field names appear hardware/vendor-specific and potentially typo-preserving, for example `RX_SIGDET_FILT_CTL` and `MPLLB_ANA_CTR_RC_FITER`. Do not "correct" spellings in consumers without checking the generated headers and register tables.

## Unresolved Cross-Chunk References

- Previous chunk should contain the start of `C20_PHY_CR1_RAWLANEAONX_DIG_RX_ADPT_CTL_1`, including the register comment and `__VAL__SHIFT`.
- Previous chunks likely contain earlier CR1 RAWLANEAONX RX groups before `ADPT_CTL_1` and possibly related lane AON TX/RX definitions needed to understand the full CR1 lane register family.
- Next chunk should complete `C20_PHY_CR2_RAWCMN_DIG_CMN_CTL`, especially `RESERVED_15_1_MASK`, and continue the CR2 raw common digital register block.
- Other chunks likely contain additional lanes, pipes, CR instances, or address-offset definitions needed to connect these masks to actual register addresses and access paths.
