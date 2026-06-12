# Chunk Research: chunk_2b4f89985083_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 29146-31574

## Scope

This chunk is a generated AMD DPCS 4.2.3 shift/mask header section for `DPCSSYS_CR1` register fields. It contains preprocessor constants only: every field is represented by a `__SHIFT` macro and/or a `_MASK` macro. There are no functions, structs, runtime branches, or direct register accesses in the chunk.

The slice starts inside the tail of `DPCSSYS_CR1_LANE2_DIG_RX_DPLL_FREQ_BOUND_1`, containing only its two mask definitions, then covers a large contiguous run of Lane 2 RX/TX/analog field definitions, Lane 3 ASIC/TX/RX/analog field definitions, common raw DPCS/MPLL/AON fields, and the beginning of RAWLANE0 PCS TX field definitions. It ends mid-register at `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN__LPD_MASK`; the remaining masks for that register continue after this chunk.

## APIs

The public interface of this chunk is a set of C preprocessor macros consumed by AMD display/DC register-access code. The naming convention is:

- `DPCSSYS_CR1_<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `DPCSSYS_CR1_<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask.
- Register comment markers such as `//DPCSSYS_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0` group the following field macros by hardware register.

Main macro families visible in this range:

- Lane 2 RX adaptation control: `ADPTCTL_ADPT_CFG_0` through `_9`, `RST_ADPT_CFG`, ATT/VGA/CTLE/DFE tap status registers, DFE even/odd DAC offsets, slicer controls, error slicer level, adaptation reset, DAC select, and CR bank address/data.
- Lane 2 RX statistics: load values, data masks, match controls, stat controls, sample count, stat counters `STAT_CNT_0` through `_6`, calibration compensation clock control, and stop control.
- Lane 2 MPHY and analog digital overrides: RX PWM/termination/stable-count registers; digital analog TX override output, TX term-code, TX EQ override, RX control/power/VCO override, RX calibration/DAC/AFE/scope/slicer/IQ controls, analog status, RX term-code, MPHY, signal-detect, and TX DCC DAC overrides.
- Lane 2 analog TX/RX registers: TX measurement, power, alternate bus, ATB, DCC DAC/control, term-code, override clock, misc/reserved registers; RX clock, CDR/deserializer, slicer, power, squelch, calibration, ATB measurement, ATB force, and reserved fields.
- Lane 3 digital ASIC controls: lane override input, TX override inputs `_0` through `_5`, TX/RX override outputs, ASIC input/output views, and RX ASIC output.
- Lane 3 TX power and diagnostics: P-state controls for `P0`, `P0S`, `P1`, and `P2`; power-up timers; DCC CR bank, DAC control/range/select/ack/address; clock alignment; LBERT control; RX stat block; TX analog override and analog TX fields.
- RAW common DPCS controls: common control, MPLLA/MPLLB overrides, bandwidth and SSC override controls, lane FSM extension, common control 1, MPLL state, TX calibration code, SRAM init done, OCLA, super analog override, PCS/FW IDs, AON RTUNE RX/TXDN/TXUP values for indices 0-7, SRAM built-in logic, power-gating overrides, supply overrides, VREF status, reset handshake override/status, reference range override, and MPLL power-down timing.
- RAWLANE0 PCS TX input controls: `XF_TX_OVRD_IN`, `XF_TX_OVRD_IN_1`, and the first part of `XF_TX_PCS_IN`.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time substitution:

1. A C source includes `dpcs_4_2_3_sh_mask.h`, directly or through a resource-specific include path.
2. Register-access helpers combine a paired register offset macro, typically from `dpcs_4_2_3_offset.h`, with these shift/mask constants.
3. Callers read, write, or update hardware bitfields by shifting values by `__SHIFT` and masking with `_MASK`.

The order in the file mirrors the generated register map. That ordering is useful for humans and for comparing against generated offset headers, but the C preprocessor does not depend on declaration order except that duplicate macro names must not be redefined incompatibly.

## State

The chunk does not allocate state. It describes hardware state layout:

- Most masks are 16-bit field masks with `L` suffixes, reflecting DPCS CR register fields such as `0x0001L`, `0x03FFL`, `0x8000L`, and `0xFFFFL`.
- Fields named `OVRD_VAL`/`OVRD_EN` represent software override value/enable pairs for TX, RX, analog, PLL, power-gating, reset, and PCS controls.
- Fields named `STATUS`, `DONE`, `ACK`, `RESULT`, `CAL`, `CNT`, or `STAT` represent hardware-observed status or counters.
- Reserved masks are explicitly defined, preserving the complete bit layout and warning readers which bits should not be repurposed without hardware confirmation.
- Lane-numbered names are part of the ABI-like register contract. Lane 2 and Lane 3 fields in this chunk are distinct even when their field layouts are structurally similar.

## Dependencies

Visible dependencies and consumers include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which supplies paired `ixDPCSSYS_CR1_*` register addresses such as `ixDPCSSYS_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0`, `ixDPCSSYS_CR1_LANE3_DIG_TX_PWRCTL_TX_PSTATE_P0`, `ixDPCSSYS_CR1_RAWCMN_DIG_CMN_CTL`, and `ixDPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`.
- Nearby generated DPCS/DCN headers, including `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dcn_4_1_0_sh_mask.h`, which contain related or nearly identical field layouts for other ASIC/register-map variants.
- AMD display register helper macros outside this chunk that conventionally consume `reg`, `ix`, `__SHIFT`, and `_MASK` symbols to perform bitfield updates.

No local include, typedef, enum, or helper macro is declared in this range.

## Risks

- Bitfield drift risk: because these constants encode hardware layout, a wrong shift or mask compiles cleanly but can program the wrong hardware bit.
- Cross-header mismatch risk: every field mask must match the corresponding register offset in `dpcs_4_2_3_offset.h`; changing only one header can silently break register access.
- Variant-copy risk: similar generated headers for DPCS/DCN versions have nearly identical names and layouts, sometimes with different mask widths/formatting. Manual edits can accidentally copy a field from the wrong ASIC version.
- Reserved-bit risk: reserved masks are present but do not enforce behavior. Callers must avoid writing reserved bits unless the hardware programming guide explicitly requires it.
- Partial-chunk risk: this chunk starts and ends inside register definitions. Analysis or regeneration tasks must consult neighboring chunks for complete `DPLL_FREQ_BOUND_1` and `RAWLANE0_DIG_PCS_XF_TX_PCS_IN` definitions.
- Direct-reference visibility risk: specific macros in this slice may not appear by literal name in obvious display code searches, because register access layers can assemble names through macros or include entire ASIC register packs.

## Unresolved Cross-Chunk References

- The `DPCSSYS_CR1_LANE2_DIG_RX_DPLL_FREQ_BOUND_1` register begins before line 29146. Its `LOWER_FREQ_BOUND__SHIFT` and `RESERVED_15_10__SHIFT` definitions are outside this chunk; only masks are visible here.
- `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN` continues after line 31574 with masks for `WIDTH`, `RATE`, `MPLLB_SEL`, `MPLL_EN`, master MPLL state bits, `DETRX_REQ`, and the reserved high bit.
- Later RAWLANE0 PCS TX output and follow-on RAWLANE/LANE common definitions are outside this chunk, so the full TX handshake view cannot be reconstructed from this slice alone.
- Earlier Lane 2 RX CDR/DPLL control definitions precede this chunk and provide context for the DPLL frequency-bound masks at the first two lines.
