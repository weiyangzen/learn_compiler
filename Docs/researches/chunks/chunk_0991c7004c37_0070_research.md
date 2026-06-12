# Chunk Research: chunk_0991c7004c37_0070

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 168443-170833

## Scope

This chunk is a generated-style C preprocessor register field map for DCN 3.2 C20 PHY CR3 lane/register blocks. It contains only `#define` constants; there are no functions, structs, enums, includes, branches, or executable statements in this range.

The visible API surface is a set of field-level macros named:

- `C20_PHY_CR3_...__<FIELD>__SHIFT`
- `C20_PHY_CR3_...__<FIELD>_MASK`

These macros encode bit positions and bit masks for 16-bit hardware register fields. The range contains 2,169 `#define` lines: 1,084 `__SHIFT` definitions and 1,085 `_MASK` definitions. Reserved fields are also exposed as macros, usually with names such as `RESERVED_15_14`.

## Register Groups Covered

The chunk begins in the middle of `C20_PHY_CR3_LANE3_DIG_ANA_XF_TX_OVRD_OUT_1` and then covers many complete Lane 3 TX/RX blocks:

- TX analog override/status fields: `TX_OVRD_OUT_2`, `TX_OVRD_OUT_3`, TX termination-code override/clock, TX DCC enable/config/calibration controls, TX static EQ override/status, TX status input/output, and TX analog CREG fields.
- ASIC RX override and ASIC-facing RX state: `DIG_ASIC_RX_OVRD_IN_*`, signal-detect and VCO override, EQ override inputs, ASIC input/output fields, miscellaneous override fields, and extended EQ override inputs.
- RX power and calibration controls: RX P-state definitions for `P0`, `P0S`, `P1`, `P2`, RX power-up timing, RX control/status, VCO calibration control/time/status, LBERT control/error, CDR controls/status, and DPLL frequency/bounds.
- RX adaptation controls and status: `RX_ADPTCTL_ADPT_CFG_*`, reset/adaptation configuration, ATT/VGA/CTLE/DFE tap status fields, slicer and DFE offset fields, DCC offset fields, fast flags, SSM configuration, and final-code status.
- RX statistic/counter logic: load values, data mask, match controls, statistic controls, sample-count fields, statistic counters, calibration compare-clock controls, stop controls, and shadow/count extension fields.
- RX IQC and analog transfer fields: IQC reset/config/status, analog RX control/power/VCO overrides, signal-detect calibration, RX calibration and DAC controls, AFE overrides, scope/slicer/IQ/IQC controls, loopback/update/sample selection, RX termination-code override/clock, RX status input/output, and RX analog CREG fields.
- The first lines of the next broad block, `C20_PHY_CR3_RAWLANE0_DIG_TX_PCS_XF_LANE_OVRD_IN_0`, appear at the end of the chunk.

## APIs And Data Model

Each register comment, for example `//C20_PHY_CR3_LANE3_DIG_RX_CDR_CDR_CTL_0`, introduces a field namespace. The following macros define how callers should pack or extract fields from that register:

- `__SHIFT` macros give the least-significant bit position for a field.
- `_MASK` macros give the field mask already shifted into register position.
- Multi-bit fields use contiguous masks such as `0x00F8L`, `0x03FFL`, or `0xFFFFL`.
- Boolean fields usually use one-bit masks such as `0x0001L`, `0x0200L`, or `0x8000L`.
- Reserved fields are still defined, which preserves the complete bit layout but also exposes bits that consumers normally should not write with arbitrary values.

The values are plain integer constants with an `L` suffix on masks. This means consumers can use them in preprocessor expressions, register read-modify-write helpers, field extraction, or register programming tables without requiring any runtime object.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. A register namespace comment appears.
2. All visible `__SHIFT` macros for that register are listed.
3. All visible `_MASK` macros for that register are listed.
4. The next register namespace comment starts the next group.

The ordering matters for human/generated consistency but does not create C execution order.

## State Represented

The state described by this chunk is hardware register state for PHY lane control and observation. Major state categories include:

- TX analog state: data rate, clock loopback, RX detect, reference select, boost, word clock, async reset, termination code, DCC calibration, static EQ pre/post values, pull direction/enables, and TX analog CREG trim/control bits.
- RX ASIC interface state: detect/reset/power/ready flags, EQ and adaptation controls, termination/VCO/PLL-related values, data-rate selection, and override-enable pairs.
- RX power and calibration state: P-state values, power-up timing, VCO calibration request/status, CDR/DPLL configuration, LBERT status, and calibration clocks.
- RX adaptation/statistics state: adaptation enable/reset/configuration bits, filter/tap/status readbacks, sample/match/statistic counter controls, and counter outputs.
- RX analog state: AFE, VREG, IQC, slicer, DFE/BYP/PHS sample selection, loopback, signal detection, DAC/VDAC controls, termination code, and CREG analog trim/status bits.

Many fields appear in value/override-enable pairs, for example a functional field plus an `OVRD_EN` or `..._OVRD_EN` bit. That pattern implies consumers must set both the value and its override-enable bit when forcing hardware behavior, while leaving override-enable clear when allowing normal hardware-controlled behavior.

## Dependencies

This chunk depends on the surrounding generated register-header convention:

- Register address macros are not defined here; these field masks/shifts must be paired with address definitions from another register-offset header or adjacent generated section.
- Consumers must know whether a register is read-only, write-only, self-clearing, or read-modify-write safe. This chunk exposes bit layouts but not access semantics beyond field names such as `SELF_CLEAR_DISABLE`, `STAT`, `OUT`, `IN`, `OVRD`, and `STATUS`.
- The field-width relationship is implicit in each mask and shift pair. Callers need the usual AMD register helper macros or equivalent masking logic to avoid writing outside the field mask.

There are no local include dependencies, type dependencies, or callable APIs visible in the chunk itself.

## Risks

- The range starts at line 168443 in the mask half of `TX_OVRD_OUT_1`; its earlier `__SHIFT` macros and first masks are outside this chunk. Any per-register reconstruction must merge with the previous chunk.
- The range ends at line 170833 after only the first mask for `RAWLANE0_DIG_TX_PCS_XF_LANE_OVRD_IN_0`; the rest of that register and the following `RAWLANE0` register groups are outside this chunk.
- Reserved-bit macros are present. Code that writes full register values must preserve reserved bits unless hardware documentation explicitly says otherwise.
- Several registers include self-clearing or clock/load fields (`*_SELF_CLR_DISABLE`, `*_LOAD_CLK`, calibration control clocks). Incorrect write ordering or stale read-modify-write behavior could produce missed pulses or stuck overrides.
- Override-value and override-enable fields are adjacent throughout TX and RX analog/ASIC groups. Setting only the value or only the enable bit can silently fail to force the intended hardware state.
- Multi-register fields are split across suffixes such as `_15_0`, `_23_16`, `_7_0`, `_23_8`, or numbered stat/counter registers. Consumers must combine them in the documented order rather than treating each register as an independent scalar.

## Unresolved Cross-Chunk References

- `C20_PHY_CR3_LANE3_DIG_ANA_XF_TX_OVRD_OUT_1`: this chunk only contains lines 168443-168449, the tail of its mask definitions. Its comment, shift definitions, and lower masks are in the previous chunk.
- `C20_PHY_CR3_RAWLANE0_DIG_TX_PCS_XF_LANE_OVRD_IN_0`: this chunk contains its comment, all visible shifts, and only `LANE_RX2TX_PAR_LB_EN_MASK` at line 170833. The remaining masks and any following lane input/status groups are in the next chunk.
- Address definitions for all registers named here are not visible in this chunk.
- Semantics for field values, enumerations, legal ranges, reset values, and access restrictions are not visible here and must come from hardware documentation or other generated headers.
