# Chunk Research: chunk_c8056c905503_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 83927-86341

## Scope

This chunk is a data-only slice of the generated DCN 4.1.0 shift/mask register-field header. It contains C preprocessor symbols for DPCSSYS CR0 and CR1 PHY/display-port controller fields, not executable code.

The requested range starts in the middle of `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE`: the `DATA_VDAC_RANGE` and `PHASE_VDAC_RANGE` shift macros are on lines 83925-83926 immediately before this chunk, while their masks are visible at lines 83931-83932. It then covers CR0 raw lane X PCS/FSM/IRQ/PMA/TX/RX/ATE field definitions, crosses the generated `addressBlock: dpcssys_cr1_rdpcstxcrind` marker at line 85052, and continues through CR1 supervisor digital/analog MPLL, clock reset, and RTUNE field definitions. The range ends cleanly at the last mask for `DPCSSYS_CR1_SUP_DIG_RTUNE_CONFIG_CNT1`; the next register group, `DPCSSYS_CR1_SUP_DIG_RTUNE_TX_CAL_CODE`, starts at line 86342 outside this chunk.

There are no structs, functions, enums, typedefs, inline helpers, or include directives in this range. The chunk has 2,415 source lines, with 2,164 `#define` directives and 249 comment header lines.

## APIs And Data Defined

The public API surface is the generated preprocessor namespace for bitfield shifts and masks. Each visible register group has symbols shaped like:

- `DPCSSYS_CR*_...__FIELD__SHIFT`
- `DPCSSYS_CR*_...__FIELD_MASK`

These macros are compile-time constants used by AMD register-access helpers and token-pasting register-field macros. They encode bit positions and bit masks only; register offsets are not provided by this file.

Major visible groups are:

- CR0 lane analog RX trim/control continuation: `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE`, `DPCSSYS_CR0_LANEX_ANA_RX_CDR_VREG`, and `DPCSSYS_CR0_LANEX_ANA_RX_VREG_CTRL` define VDAC ranges, CDR/vreg gain and bypass controls, ATB measurement selectors, and reserved high bits.
- CR0 raw lane PCS TX/RX interface: `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_*` and `RX_*` groups define override and PCS input/output fields for reset, request/ack, rate, width, P-state, low-power detect, MPLL selection/enabling, DETRX, VBOOST, IBOOST, beacon, data enable, async data, adaptation, VCO/ref load overrides, termination controls, RX validity, loopback, and lane numbering.
- CR0 lane PCS ATE/test fields: `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_ATE_*` groups expose scan/test override fields for TX/RX, including rate/width/P-state, MPLL state, RX LOS thresholds, VCO/ref load overrides, test pattern/data enables, and TX beacon/async controls.
- CR0 FSM and calibration fields: `DPCSSYS_CR0_RAWLANEX_DIG_FSM_*` groups define override control, memory/status monitors, fast-state timing or bypass values, calibration/adaptation flags, CR lock, TX DCC flags/status, OCLA monitor selection, TX EQ update flags, CMN calibration status, and RX IQ phase offset.
- CR0 interrupt controls: `DPCSSYS_CR0_RAWLANEX_DIG_IRQ_CTL_*` groups define event bits and clear/mask bits for RX reset/request/rate/P-state/adaptation, PH2 calibration, lane transceiver mode, lane loopback, DCC on-demand, and TX reset/request events.
- CR0 PMA and lane TX/RX control bridge fields: `DPCSSYS_CR0_RAWLANEX_DIG_PMA_XF_*`, `TX_CTL_*`, and `RX_CTL_*` groups bridge PCS/PMA status and overrides for lane/supervisor PMA handoff, TX/RX PMA inputs, RTUNE, MPHY, RX adaptation, TX FSM and clocks, RX LOS masks, data-enable override, and OCLA selectors.
- CR1 supervisor digital fields: `DPCSSYS_CR1_SUP_DIG_*` groups define ID code, refclk override, MPLLA/MPLLB divider and HDMI clock overrides, MPLL override input sets, SSC peak/stepsize values, charge-pump overrides, supervisor/prescaler/lane-level overrides, ASIC input mirrors, bandgap input, PMA version ID, and supervisor override outputs.
- CR1 supervisor analog fields: `DPCSSYS_CR1_SUP_ANA_*` groups define prescaler, RTUNE, bandgap, switch power measurement, pre-regulator/vref/probe controls, MPLLAB misc/override/ATB controls, MPLLAB VREG/outclk/lock/CTR/PMIX tuning fields, and reserved analog bit ranges.
- CR1 MPLL power/clock/SSC/RTUNE fields: `DPCSSYS_CR1_SUP_DIG_MPLLA_*` and `MPLLB_*` power-control groups define override bits for MPLL calibration/reset/analog enable/clock enables, HDMI divider clock disable, power-control FSM status, lock/stable/gearshift/pclk timers, DAC range/output, SSC spread type, clock-reset power-up timers, VPHUD, and RTUNE set/stat/config counters.

## Control Flow

This chunk has no runtime control flow. It affects execution only when compiled into consumers that use the generated constants for MMIO or indirect-register bitfield access.

The typical consuming flow is:

1. A DCN 4.1.0 display or PHY implementation includes `dcn_4_1_0_sh_mask.h` alongside the matching offset/base headers.
2. Register helper macros paste a register and field name into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` symbols.
3. The helper computes masked writes or reads by shifting field values and applying the field mask.
4. The resulting operation programs or samples DPCSSYS CR0/CR1 PCS, PMA, MPLL, analog trim, interrupt, calibration, and RTUNE hardware state.

Because these are only field definitions, the chunk does not reveal the call order for link training, clock bring-up, reset sequencing, interrupt handling, or calibration. The visible field names still imply hardware sequencing constraints: reset/request/ack fields, override-enable/value pairs, clear/mask interrupt pairs, FSM status fields, MPLL lock/status fields, and timer fields must be used in coherent external code.

## State And Data Effects

The macros themselves are immutable compile-time data and do not read or write state. Consumers that use them can affect or observe several hardware state domains:

- Lane PCS state for CR0: TX/RX reset, request, acknowledge, rate/width/P-state, low-power detect, data enable, async data, beacon, DETRX, VBOOST/IBOOST, and loopback controls.
- Lane RX adaptation and calibration state: AFE/DFE adaptation, PH2 calibration, VCO/ref load overrides, RX equalization overrides, RX FOM/ACK status, IQ/phase offsets, and continuous adaptation/off-cancel status.
- Lane interrupt state: event bits, event clear bits, and IRQ mask fields for RX/TX state changes, calibration requests, lane mode, loopback, and DCC on-demand events.
- PMA bridge state: PCS-to-PMA and PMA-to-PCS handoff fields, supervisor PMA inputs, MPHY mode override, TX/RX control status, and PMA RTUNE control.
- CR1 supervisor and MPLL state: refclk source and mode selection, MPLLA/MPLLB dividers, HDMI/div clocks, override enables, SSC parameters, charge-pump values, bandgap/vref/prescaler analog controls, MPLL power-control FSM status, MPLL lock/cal/reset/analog enable bits, and RTUNE calibration set/stat values.

Several register groups use value/override-enable pairings, for example `*_OVRD_VAL` with `*_OVRD_EN` or clock-enable fields with `*_OVRD_EN`. Consumers must treat the enable bit as part of the state transition; writing the value without enabling the override may be inert, while enabling stale override values may force unexpected PHY behavior.

## Dependencies

- The same source file defines surrounding field groups before and after this chunk. This chunk depends on the file-level include guard and the rest of the generated header outside the requested range for a complete C header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` supplies the matching offset-level register API for DCN 4.1.0. For the DPCSSYS CR1 region, the visible offset header exposes indirect access windows such as `regDPCSSYS_CR1_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR1_DPCSSYS_CR_DATA`; this shift/mask chunk supplies the field layout behind those register definitions.
- Neighbor generated ASIC headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/` and `.../dcn/` define similar DPCSSYS fields for other IP revisions. The representative fields `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN__PSTATE_MASK` and `DPCSSYS_CR1_SUP_DIG_MPLLA_MPLL_PWR_CTL_STAT__MPLL_LOCK_MASK` also appear in DPCS 3.1.4/4.2.x headers, so consumers must include the correct ASIC-version header to avoid silently using the wrong register contract.
- Exact field macros searched from this chunk were not found in display C call sites in the local tree, outside generated headers. That suggests these symbols may be consumed indirectly by token-pasting macros, used by generated tables not matching the sampled names, reserved for lower-level PHY bring-up, or currently unused in this source subset.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can corrupt unrelated bits in the same hardware register, especially because most visible registers are 16-bit packed control/status words.
- Field naming is part of the API. Register helper macros commonly rely on exact token-pasted names; renaming a field or changing underscore placement can break builds even if the numeric value is unchanged.
- Reserved fields are explicitly represented by masks such as `RESERVED_*_MASK`. Consumers should avoid writing non-default reserved bits unless hardware documentation requires it.
- Override value and override-enable fields must be kept paired. Examples throughout CR0 PCS/PMA and CR1 MPLL supervisor groups expose both the data value and an enable/control bit; using only one side risks ineffective writes or unintended forced hardware state.
- Interrupt fields appear in event, clear, and mask variants. Mixing up event-read macros, clear-write macros, and mask macros would compile but can lose interrupts or leave events stuck.
- Many CR0 groups are `RAWLANEX` or `LANEX`, meaning the same field layout is reused for lane instances or indirect lane windows. Instance selection is not encoded in these field masks; it comes from external addressing/indexing code.
- MPLLA and MPLLB groups are intentionally symmetric. Copy/paste edits between A and B variants are high risk because the macros may still compile while steering the wrong PLL.
- The chunk starts mid-register group for `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE`; chunk-local completeness checks will see masks for fields whose shift definitions are partly outside this range.
- The chunk follows generated formatting and naming. Manual edits should be avoided unless they are synchronized with the source register database or generator output.

## Unresolved Cross-Chunk References

- Lines before 83927 contain the beginning of `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE` and earlier CR0 lane analog RX groups. The chunk cannot fully validate that register group without lines 83924-83926 and preceding context.
- Lines after 86341 continue CR1 supervisor RTUNE and analog MPLL override-output groups, starting with `DPCSSYS_CR1_SUP_DIG_RTUNE_TX_CAL_CODE` at line 86342. Whole-CR1 supervisor coverage requires later chunks.
- The file sections for concrete lane instances, other CR blocks, and likely `SUPX` variants are outside this chunk. The relationship between `LANEX`/`RAWLANEX` macros and per-lane instance macros remains a cross-chunk concern.
- The offset/base definitions and any indirect-address programming sequence for DPCSSYS CR0/CR1 are outside this chunk. This report cannot prove which `ADDR`/`DATA` window or base index each field group uses.
- Runtime users that order resets, MPLL enable/lock polling, SSC programming, RTUNE calibration, and interrupt handling are outside this generated header. The required sequencing must be reconstructed from driver code or hardware documentation in other chunks/files.
