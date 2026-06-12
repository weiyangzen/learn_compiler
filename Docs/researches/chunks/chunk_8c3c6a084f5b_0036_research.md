# Chunk Research: chunk_8c3c6a084f5b_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 86536-88896

## Scope

This chunk is a generated-style AMDGPU NBIO 6.1 shift/mask header segment for the `DWC_E12MP_PHY_X4_NS_X4_2` DesignWare E12MP PHY X4 instance. It contains 2,147 C preprocessor `#define` constants across 214 commented register blocks. Each exposed constant is either a register-field bit shift (`__SHIFT`) or register-field bit mask (`_MASK`) for 16-bit PHY-side register fields.

There are no functions, structs, enums, runtime variables, branches, loops, or preprocessor conditionals in this range. The chunk is compile-time register-layout API used by driver code that includes this header and combines these field constants with companion register offsets and values.

The requested line range begins inside the mask half of `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_MPLLB_MPLL_PWR_CTL_STAT` and ends inside the mask half of `DWC_E12MP_PHY_X4_NS_X4_2_LANE1_DIG_ASIC_RX_ASIC_IN_0`.

## APIs and Exposed Constants

The API surface is a flat macro namespace. Macro names encode register path, field name, and whether the constant is a shift or mask:

- `DWC_E12MP_PHY_X4_NS_X4_2_...__FIELD__SHIFT`: bit position for `FIELD`.
- `DWC_E12MP_PHY_X4_NS_X4_2_...__FIELD_MASK`: bit mask for `FIELD`.

The main register groups visible in this chunk are:

- `SUP_DIG_MPLLB_MPLL_PWR_CTL_*`: starts with remaining status masks for MPLLB power-control state (`MPLL_TOOSLOW`, `CHKFRQ_DONE`, `MPLL_CAL_RDY`, lane ownership, output clock enables, reset, analog enable), then defines timing threshold, coarse-tune, skip-calibration, and spread-spectrum clocking fields. These model MPLLB bring-up, calibration, feedback clock, PCLK, VCO stabilization, and SSC frequency/phase controls.
- `SUP_ANA_MPLLA_*` and `SUP_ANA_MPLLB_*`: analog supervisor fields for MPLLA/MPLLB miscellaneous low-power regulator controls, override enables/register bits for enable/calibration/feedback/reset, and ATB measurement or force/override selection bits.
- `SUP_ANA_RTUNE_CTRL`, `SUP_ANA_SWITCH_*`, and `SUP_ANA_BG`: analog supervisor fields for resistor tuning, switch power/misc measurement muxes, and bandgap/reference settings.
- `SUP_DIG_RTUNE_*`: digital RTUNE configuration, status, set-value, and status-value fields for RX, TX down, and TX up termination tuning. These include timeout/done/status bits, override enable, lane selectors, fine/coarse tune selection, and value fields.
- `LANE0_DIG_ASIC_*`: lane 0 digital ASIC-facing override and mirror fields. These cover lane loopbacks, TX and RX override input fields, TX/RX acknowledgement/status outputs, and ASIC input mirrors for reset, invert, data enable, request, low-power detect, pstate, rate, width, MPLLB selection, detect-RX request, RX CDR/VCO load values, CDR/SSC/align/LOS/termination controls, and RX equalization controls.
- `LANE0_DIG_TX_PWRCTL_*` and `LANE0_DIG_RX_PWRCTL_*`: lane 0 TX/RX pstate encoding and power-up sequencing fields. These include pstate P0/P0S/P1/P2 fields, power-up timing thresholds, reset pulse widths, and RX power-up control bits.
- `LANE0_DIG_TX_LBERT_CTL`, `LANE0_DIG_RX_LBERT_CTL`, and `LANE0_DIG_RX_LBERT_ERR`: lane 0 loopback/BERT controls and error-counter fields.
- `LANE0_DIG_RX_VCOCAL_*`: RX VCO calibration controls, calibration timing, and status fields such as calibration enable, mode, load/ref values, calibration thresholds, done/timeout status, and state indicators.
- `LANE0_DIG_RX_CDR_*`, `LANE0_DIG_RX_DPLL_*`, and `LANE0_DIG_RX_RX_ALIGN_XAUI_COMM_MASK`: lane 0 CDR/DPLL and RX alignment controls/status. Fields include CDR enable, gain/track settings, SSC-related controls, accumulator/frequency fields, DPLL frequency bounds, and XAUI comma-mask bits.
- `LANE0_DIG_RX_ADPTCTL_*`: lane 0 RX adaptation configuration and status fields. These include adaptation enables, manual/override controls, update timers, lock/power-status indications, ATT/VGA/CTLE/DFE tap status fields, slicer controls, VDAC offsets, and DFE bypass/error-slicer settings.
- `LANE0_DIG_RX_STAT_*`: lane 0 RX statistics/match controls. Fields define data masks, match controls, statistic controls, sample counts, statistic counters, match controls 2-5, and calibration compare clock controls.
- `LANE0_DIG_ANA_*`: lane 0 digital-to-analog override output fields for TX/RX controls, term codes, equalization, RX power/VCO, RX calibration, DAC controls/selectors, AFE/CTLE/scope/slicer settings, IQ phase/sense, analog signal-change enables, phase-adjust clock, and analog status.
- `LANE0_ANA_TX_*` and `LANE0_ANA_RX_*`: lane 0 analog TX/RX fields for TX override measurements, TX power override, alternate bus, ATB controls, VBOOST, termination-code fields, IBOOST, TX override clock/misc, RX ATB/IQ skew, DCC override, RX power controls, register reference, CDR AFE, RX misc override, calibration muxes, termination, slicer control, and VREG ATB.
- `LANE1_DIG_ASIC_*`: the beginning of lane 1 digital ASIC-facing definitions. This chunk covers lane loopback override, TX override input/output, RX override input/output and equalization override, ASIC lane input, TX ASIC input/output, and starts RX ASIC input 0.

Representative field patterns are repeated across lane 0 and the start of lane 1: single-bit control/status masks (`0x0001L`, `0x0002L`, etc.), small multi-bit pstate/rate/width fields, 8-bit or wider calibration/load/count fields, and high-bit reserved masks such as `RESERVED_15_*`.

## Control Flow

There is no executable control flow in this chunk. The declaration order is generated hardware-register order:

1. Finish the previous MPLLB supervisor status register.
2. Define MPLLB supervisor timing, calibration, SSC, analog, and RTUNE field layouts.
3. Define a complete lane 0 field-layout sequence, moving from ASIC overrides through power, calibration, CDR/DPLL, adaptation/statistics, digital analog-output controls, and lane analog controls.
4. Begin the corresponding lane 1 ASIC-facing field-layout sequence.

Runtime control flow lives in consumers of this header. Such code typically reads or writes hardware registers by using companion offset macros, then extracts fields with `MASK` and `SHIFT` constants or constructs register values by shifting a field value and masking it.

## State and Data Model

The software state represented here is compile-time metadata only: a mapping from named hardware fields to bit positions and masks. Mutable state is the underlying NBIO/DWC PHY hardware register state.

The modeled hardware state includes:

- MPLLB power, clock, calibration, and spread-spectrum state.
- Supervisor analog measurement, override, bandgap, and RTUNE state.
- Per-lane TX/RX request, acknowledgement, reset, power-state, width/rate, and loopback state.
- Per-lane TX/RX power sequencing and pstate timing.
- RX VCO calibration, CDR tracking, DPLL frequency, adaptation, equalization, slicer, VDAC, and statistics state.
- Digital-to-analog override outputs and analog TX/RX measurement/control state.

The constants use a 16-bit field layout convention in this slice: masks are suffixed with `L` and mostly fit within `0x0000L`-`0xFFFFL`; reserved fields explicitly preserve unused bit ranges. Consumers must treat the reserved masks as layout information, not as fields to program arbitrarily.

## Dependencies

This chunk depends on companion generated AMDGPU NBIO headers for a complete register programming contract:

- Offset/address macros from the matching NBIO 6.1 register-offset header identify which MMIO/SMN register each field layout applies to.
- Default-value macros from `nbio_6_1_default.h` provide reset/default register values for the same register names; for example the MPLLB timing register in this chunk has a matching `_DEFAULT` macro in that file.
- Runtime users include AMDGPU NBIO and power-management code that include `nbio_6_1_sh_mask.h`, such as `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and Vega include aggregators under `pm/powerplay/hwmgr/`.

The generated naming must remain synchronized across headers. A `MASK`/`SHIFT` constant from this file is only meaningful with the matching register offset and hardware generation. The lane-specific groups also depend on consumers choosing the correct concrete lane prefix (`LANE0`, `LANE1`, etc.) instead of mixing fields across lanes.

## Risks

Because these are untyped preprocessor macros, the compiler cannot verify that a field mask is used with the correct register address, lane, PHY instance, or register generation. A valid-looking macro from this chunk can silently produce a bad register access if paired with a mismatched offset or default.

High-risk fields are those that affect link bring-up and analog behavior rather than passive status reporting: MPLLB power/calibration/timing fields, SSC settings, RTUNE controls, TX/RX pstate and power-up timing, reset/disable bits, CDR/DPLL tuning, VCO calibration controls, RX adaptation/equalization settings, slicer/VDAC offsets, termination controls, and analog override/measurement muxes. Incorrect programming can affect PCIe/PCS link training, clock stability, lane power transitions, signal integrity, calibration completion, or diagnostics.

Reserved masks are explicitly present throughout the chunk. Write paths that build full register values must preserve reserved bits according to the hardware programming model; blindly writing generated values over full 16-bit registers can be risky if reserved bits are not documented as write-safe.

The lane 0 and lane 1 ASIC-facing definitions are highly repetitive. Copy/paste or generation drift could produce hard-to-review errors where a `LANE0` field is used for `LANE1`, or where matching `__SHIFT` and `_MASK` constants no longer agree.

## Unresolved Cross-Chunk References

The first complete register context is outside this range. Lines 86536-86547 contain only the trailing masks for `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_MPLLB_MPLL_PWR_CTL_STAT`; the corresponding comment, shifts, and first mask (`FSM_STATE_MASK`) appear immediately before the requested chunk.

The line range ends before `DWC_E12MP_PHY_X4_NS_X4_2_LANE1_DIG_ASIC_RX_ASIC_IN_0` is complete. Lines 88880-88896 include the end of its shifts and most masks through `CDR_TRACK_EN_MASK`; the remaining `RESERVED_15_15_MASK` and the following lane 1 RX ASIC input/equalization/register groups continue after the chunk.

The source does not show register addresses, default values, or runtime register-access helpers in this slice. The merged per-file research should cross-reference the adjacent offset/default headers and runtime NBIO/PM include users to determine exactly where these field layouts are consumed.
