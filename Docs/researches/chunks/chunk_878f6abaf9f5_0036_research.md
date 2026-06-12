# Chunk Research: chunk_878f6abaf9f5_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 85118-87543

## Scope

This chunk is part of a generated AMD DPCS 4.2.3 shift/mask header. It exports C preprocessor macros only: each register field has a `__SHIFT` macro and usually a corresponding `_MASK` macro. There are no functions, types, runtime branches, or local storage in this range.

The line range starts inside `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS` and ends inside `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_RX_PCS_IN`, so the first and last register groups are incomplete within this chunk.

## API Surface

The public API is a set of register-field constants named with the pattern:

- `DPCSSYS_CR4_<block>__<field>__SHIFT`
- `DPCSSYS_CR4_<block>__<field>_MASK`

Major register families covered here:

- `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_*`: lane 2 RX adaptation status and control fields for ATT/VGA/CTLE/DFE taps, DFE data/error VDAC offsets, slicer controls, adaptation reset, DAC control selection, and CR bank address/data.
- `DPCSSYS_CR4_LANE2_DIG_RX_STAT_*`: lane 2 RX statistic/load/match/control/counter fields including sample counter, statistic counters 0-6, match controls, clock controls, and statistic stop.
- `DPCSSYS_CR4_LANE2_DIG_MPHY_*`: lane 2 MPHY RX PWM/termination/stable-count fields.
- `DPCSSYS_CR4_LANE2_DIG_ANA_*` and `DPCSSYS_CR4_LANE2_ANA_*`: lane 2 analog TX/RX override, status, calibration, termination, EQ, DCC, ATB, power, clock, and reserved register fields.
- `DPCSSYS_CR4_LANE3_DIG_ASIC_*`: lane 3 ASIC-facing override/input/output fields for lane loopback, TX request/pstate/rate/width/data enable, TX cursor/drive controls, HDMI mode, RX adaptation status, and ASIC input/output mirrors.
- `DPCSSYS_CR4_LANE3_DIG_TX_PWRCTL_*`: lane 3 TX power-control pstate configuration, power-up timing, DCC CR bank, DCC DAC control/range/select/ack/address, TX clock alignment, and LBERT control.
- `DPCSSYS_CR4_LANE3_DIG_RX_STAT_*`: lane 3 RX statistic fields parallel to the lane 2 RX statistic group.
- `DPCSSYS_CR4_LANE3_DIG_ANA_*` and `DPCSSYS_CR4_LANE3_ANA_*`: lane 3 analog TX override/status/DCC/power/ATB/termination/misc/reserved fields.
- `DPCSSYS_CR4_RAWCMN_DIG_*`: common raw PHY controls for PHY reset, MPLLA/MPLLB overrides, SSC/fract-N settings, common control, MPLL state, calibration/status, AON rtune values, SRAM config, power-gate/supply/resistor/reference overrides, and miscellaneous common configuration.
- `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_*`: rawlane0 PCS crossbar TX/RX override and PCS input/output fields.

All values are hexadecimal integer constants, mostly 16-bit masks with `L` suffixes. Consumers combine these macros with corresponding register offsets from the paired DPCS 4.2.3 offset header and AMD register helper macros to read, write, mask, and shift hardware register fields.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated register-map ordering:

1. Lane 2 RX adaptation/statistic and analog field definitions continue from the previous chunk.
2. The chunk transitions to lane 3 ASIC, TX power-control, RX statistic, and analog field definitions.
3. It then moves to CR4 raw common definitions.
4. It ends in rawlane0 PCS TX/RX crossbar field definitions.

Any actual sequencing, polling, reset ordering, read-modify-write behavior, or self-clearing behavior is implemented by consumer driver code and hardware, not by this header.

## State Model

The macros describe hardware state fields, not software-owned state. Visible state categories include:

- Adaptation status and control: `ATT_ADPT_CODE`, `VGA_ADPT_CODE`, `CTLE_*_ADPT_CODE`, `DFE_TAP*_ADPT_CODE`, `ASM1_DONE`/`ASM1_DON`, `RESET_ASM1`, adaptation request/continuous/off-cancel controls, and DFE/slicer offset fields.
- RX statistic machinery: pattern masks/matches, statistic source/shift selections, counter enables, pause/clock controls, sample counts, statistic counters, and stop controls.
- TX analog and power state controls: TX reference generation, VCM hold, clock enables, reset, serial/data enable, RX detect allowance, DCC compensation calibration, VBOOST, and timing fields.
- RX analog controls: AFE, CDR, deserializer, VCO, calibration muxes, DAC controls, ATT/VGA/CTLE settings, scope, slicer, IQ phase adjustment, and status readbacks.
- ASIC and PCS handshakes: request/ack, reset, pstate, rate, width, LPD, MPLL selection/enables, detect-RX request/result, data enable, loopback, adaptation enables, and override-enable bits.
- Common PHY controls: PHY function reset, MPLLA/MPLLB divider/bandwidth/SSC/fract-N overrides, MPLL state/bank selection, SRAM init indication, rtune values, power-gate controls, supply and resistor overrides, reference range override, and common miscellaneous controls.

Many fields are paired as `<signal>_OVRD_VAL` and `<signal>_OVRD_EN`; the value bit has effect only when the corresponding override-enable bit is asserted by consumer code or hardware rules.

## Dependencies

- This header depends on the C preprocessor; it has no include-time computation in this chunk.
- The macros are meaningful only with the matching DPCS 4.2.3 register offset definitions and the hardware register database for the target ASIC/IP revision.
- The direct include pattern for this DPCS 4.2.3 shift/mask header elsewhere in the repository is the DCN 3.1.6 resource path, which includes `dpcs/dpcs_4_2_3_offset.h` together with this file.
- Consumer code is expected to use AMD GPU/display register access helpers that know the base address, instance, offset, mask, and shift conventions.
- The comments beginning with `//DPCSSYS_...` are register group markers generated into the header; they are not parsed by C but are useful for chunk and register-family boundaries.

## Risks

- Bitfield drift risk: these constants are ASIC/IP-version-specific. Reusing a same-named or similar field from another DPCS/DCN header can silently program the wrong bit.
- Boundary risk: this chunk starts after the comment for `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS`; the register name is inferable from the macro names but the full group begins in the previous chunk. It also ends before all masks for `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_RX_PCS_IN` are visible.
- Reserved-field risk: many groups expose `RESERVED*` shift/mask macros. Consumer code should not treat those as writable feature fields unless hardware documentation explicitly requires preserving or setting them.
- Override risk: fields ending in `_OVRD_EN`, `_OVRD_VAL`, `_SELF_CLEAR_DISABLE`, reset, clock, power, and calibration names can change live PHY behavior. Incorrect read-modify-write or stale masks can disrupt display link bring-up, PHY calibration, or power transitions.
- Width/sign risk: most masks are 16-bit fields with `L` suffixes, but field widths vary. Callers must shift and mask before composing register values, especially for multi-register fields such as split timing, EQ, and rtune values.
- Generated-header maintenance risk: manual edits to one shift or mask can compile cleanly while breaking hardware programming. Changes should be regenerated or checked against the authoritative register database and the paired offset header.

## Unresolved Cross-Chunk References

- Previous chunk: the `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS` group marker and any immediately preceding lane 2 adaptation reset/config fields are outside this line range.
- Next chunk: remaining masks for `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_RX_PCS_IN` and the following `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_RX_PCS_IN_1` group continue after line 87543.
- Offset definitions are not in this file. The corresponding register addresses/offsets must be taken from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.
- Legal values, reset values, access permissions, side effects, and required sequencing are not specified by these macros. They require hardware documentation or the driver code that consumes these fields.
