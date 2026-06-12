# Chunk Research: chunk_f0517628e26a_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 31015-33377

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It contains C preprocessor constants for DPCS lane/common/raw-lane bitfields, not executable driver logic.

The range starts inside `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT`, continues through late lane 2 analog/RX definitions, covers a large lane 3 digital/analog definition block, covers common RAWCMN PHY/MPLL/AON controls, and ends inside `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_ATE_OVRD_IN`. Both chunk boundaries split register groups, so this chunk is not a standalone generated unit.

## APIs And Data Defined

- Public API surface is 2,142 `#define` macros in the generated form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible macros consist of 1,072 shift definitions and 1,070 mask definitions. The mismatch is caused by the starting boundary missing early shifts for `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT` and the ending boundary including only part of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_ATE_OVRD_IN`.
- Register comments identify 221 visible register groups.
- Lane 2 coverage is mainly analog RX/TX tail data: RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ/term-code, MPHY and signal-detect overrides, TX DCC/override outputs, analog TX measurement/power/ATB/DCC/term-code/misc/reserved registers, and analog RX clock/CDR/slicer/power/squelch/calibration/ATB/reserved registers.
- Lane 3 coverage is broader and includes ASIC-facing digital lane/TX/RX override and status fields, TX power-control pstate and timing fields, DCC DAC bank/control fields, TX clock-align and LBERT control, RX statistic match/control/sample/counter/stop fields, digital analog TX/status/term/DCC/equalization fields, and analog TX measurement/power/ATB/DCC/term-code/misc/reserved fields.
- RAWCMN coverage defines common PHY controls: `PHY_FUNC_RST`, MPLLA/MPLLB clock divider, bandwidth, spread-spectrum, fractional-N, state-control, SRAM/OCLA, supervisor analog overrides, firmware/raw ID fields, RTUNE values for lanes 0-7, AON power-gate/supervisor/reservation/ref-range/misc controls, and common reset/resource handshake fields.
- RAWLANE0 coverage begins the raw PCS transfer interface for TX/RX: TX override inputs, TX PCS input/output, RX override inputs, RX PCS input/output, RX adaptation acknowledgment/FOM, RX TX-pre/main/post direction fields, lane number, reserved registers, and part of ATE override input fields.

## Control Flow

There is no runtime control flow in this chunk. These definitions are compile-time register metadata.

The typical consuming flow is:

1. DCN 3.1.5 resource code includes `dpcs_4_2_2_offset.h` for register addresses and this header for field shifts/masks.
2. AMD display register helper macros token-paste register and field names to obtain `__SHIFT` and `_MASK` constants.
3. Callers pack, mask, read, or update DPCS hardware fields through MMIO read/write/update helpers.

This chunk affects runtime behavior indirectly. If a macro value is wrong, code can still compile while programming the wrong lane state, PLL control, analog power bit, calibration field, test/ATE override, or status/ack bit.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes itself.
- It defines compile-time layout for DPCS hardware state on DCN 3.1.5-era AMD display hardware using DPCS 4.2.2.
- Consumer-visible state includes lane 2 analog RX/TX calibration and measurement settings, lane 3 TX/RX request/ack/pstate/rate/width/loopback/HDMI-mode controls, DCC calibration and DAC controls, RX statistic counters and match masks, common MPLLA/MPLLB clocking and spread-spectrum controls, PHY reset/state/power-gate handshakes, RTUNE values, raw-lane PCS TX/RX transfer controls, RX adaptation status/FOM, and ATE override controls.
- Repeated lane/register families are instance-specific compile-time data. Prefixes such as `LANE2`, `LANE3`, `RAWCMN`, and `RAWLANE0` are part of the API and select different hardware blocks.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes this header together with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`.
- The matching offset header supplies `ix...` register addresses. This chunk supplies only field positions and masks.
- `dcn315_resource.c` also includes `dcn_3_1_5_offset.h` and `dcn_3_1_5_sh_mask.h`; DPCS register metadata is combined with broader DCN register metadata in resource construction and register helper tables.
- Runtime semantics depend on AMD display MMIO helper macros and on code paths that choose field values and sequencing. Those consumers are outside this generated header slice.
- The authoritative source for these constants is the generated ASIC register database, not visible in this chunk.

## Risks And Invariants

- Exact numeric values are the main invariant. A one-bit shift or mask error can silently corrupt hardware programming.
- Shift/mask pairs should remain aligned at file scope. Apparent missing pairs at this chunk's first and last lines are boundary artifacts, not necessarily file-level defects.
- Token spelling is API. Renaming prefixes, fields, `__SHIFT`, or `_MASK` suffixes can break token-pasted consumers even if the numeric values remain unchanged.
- Lane-specific prefixes must not be mixed. Using a `LANE2` field with a `LANE3` offset, or a `RAWLANE0` field with a different raw-lane address, would target the wrong physical or logical block.
- Override fields often come in value/enable pairs, such as `*_OVRD_VAL` and `*_OVRD_EN`; consumers must set both consistently.
- Status/ack/readback fields such as TX/RX acknowledgments, RX adaptation status, DCC DAC acknowledgment, calibration results, power-stable signals, and statistic counters may have hardware timing, latch, or clear semantics not represented in this header.
- `RESERVED`, `NC`, and lowercase generated field names such as `data`, `ovrd_*`, and `*_reg` are intentional generated names and should not be normalized without regenerating all related headers and consumers.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the beginning of `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT`, including its comment and early shifts for `RESERVED`, `RX_ANA_DATA_RATE`, `RX_ANA_WORD_CLK_EN`, `RX_ANA_DIV4_EN`, and `RX_ANA_DFE_TAPS_EN`.
- Lines after this chunk complete `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_ATE_OVRD_IN` with the remaining masks, then continue into `RX_EQ_DELTA_IQ_OVRD_IN`, `TXRX_TERM_CTRL_*`, and later raw-lane fields.
- Earlier chunks likely contain the start of lane 2 digital ASIC, TX power-control, RX power-control, VCO/calibration, RX adaptation, RX statistics, and digital analog TX equalization definitions that this chunk continues after.
- Later chunks likely continue RAWLANE0 and possibly additional raw-lane/common replicated blocks.
- Register offsets, helper macros, and the code that sequences link training, power state changes, analog calibration, DCC updates, RX statistics, RTUNE handling, and ATE/test overrides are outside this chunk.
