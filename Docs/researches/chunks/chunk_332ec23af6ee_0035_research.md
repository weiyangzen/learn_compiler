# Chunk Research: chunk_332ec23af6ee_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 82708-85117

## Scope

This chunk is a generated AMD DPCS 4.2.3 shift/mask header segment for the `DPCSSYS_CR4` lane register space. It exports C preprocessor constants for register bitfield shifts and masks; it contains no C functions, structs, data objects, runtime branches, loops, or direct register I/O.

The line range starts in the middle of `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`, after that register's first two shift macros were defined by the previous chunk. It then completes lane 1 RX power, VCO calibration, RX CDR/DPLL, adaptation/status, MPHY, digital/analog override, and analog TX/RX field definitions. The range then begins lane 2 and continues through lane 2 ASIC interface, TX power, RX power, VCO calibration, CDR/DPLL, and RX adaptation configuration fields. It ends at the comment for `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS`; the actual ATT status field macros are in the next chunk.

## API Surface

The exported API is the generated macro set:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major lane 1 register families in this chunk include:

- RX power-control P-states and timings: `RX_PSTATE_P1`, `RX_PSTATE_P2`, and `RX_PWRUP_TIME_1` through `RX_PWRUP_TIME_3`.
- RX VCO calibration controls, timing, and status: `RX_VCO_CAL_CTRL_0` through `_2`, `RX_VCO_CAL_TIME_0` through `_1`, and `RX_VCO_STAT_0` through `_2`.
- RX alignment, LBERT, CDR, DPLL, and frequency-bound controls: `RX_ALIGN_XAUI_COMM_MASK`, `RX_LBERT_CTL`, `RX_LBERT_ERR`, `RX_CDR_CDR_CTL_0` through `_4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and `RX_DPLL_FREQ_BOUND_0/_1`.
- RX adaptation controls and status: `RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset controls, ATT/VGA/CTLE/DFE status registers, slicer controls, DFE VDAC offsets, error levels, DAC selector registers, and CR bank address/data.
- RX statistics and counters: load value, data mask, match controls, statistic controls, sample count, statistic counters 0-6, calibration compare clock control, and stat stop.
- MPHY RX low-speed and PWM controls.
- Digital-to-analog override outputs for TX, RX, term codes, TX EQ, RX VCO, RX calibration, RX DAC/AFE/CTLE/scope/slicer/IQ/calibration, analog status, MPHY, signal detect, and TX DCC DAC.
- Lane 1 analog TX/RX field definitions for override measurement, power override, alternate bus, ATB, DCC, term code, clocks, misc, reserved, RX clock/CDR/slicer/power/squelch/calibration/ATB/force registers.

Major lane 2 register families in this chunk include:

- Digital ASIC override and ASIC input/output interfaces for lane, TX, RX, RX EQ, RX CDR VCO, OCLA, and late extra override groups.
- TX power-control P-states `P0`, `P0S`, `P1`, `P2`; TX power-up timings; TX DCC CR bank, DAC control/range/select/ack/address; TX clock alignment; and TX LBERT control.
- RX power-control P-states `P0`, `P0S`, `P1`, `P2`; RX power-up timings; RX VCO calibration controls/timers/status; RX alignment/LBERT; RX CDR/DPLL/frequency-bound controls; and RX adaptation configuration registers `ADPT_CFG_0` through `ADPT_CFG_9` plus `RST_ADPT_CFG`.

The corresponding register index macros are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, for example lane 1 RX power/adaptation offsets around `0x1140`-`0x117f` and lane 2 offsets around `0x1200`-`0x127f`.

## Control Flow

There is no executable control flow. The implied consumer flow is:

1. Select the matching `ixDPCSSYS_CR4_*` register offset from `dpcs_4_2_3_offset.h`.
2. Pack or decode a field using this chunk's `__SHIFT` and `_MASK` constants.
3. Access the register through AMDGPU display/DPCS register helpers supplied elsewhere.

At the hardware level, the fields support ordered lane bring-up and diagnostics: program or observe ASIC override paths, enable TX/RX analog and digital blocks by P-state, apply timing windows, control DCC and VCO calibration, tune or monitor CDR/DPLL behavior, run RX adaptation, and read counters/status.

## State Represented

Lane 1 state represented here includes RX analog front-end, clock regulator, clock, DESER, CDR, VCO reset/calibration/continuous-calibration, and digital-clock enable bits for P1/P2; RX power-up timing fields; VCO calibration state, final counter, correctness/up/too-fast status, and FSM state; LBERT sync/error fields; CDR phase/frequency update gains, SSC on/off counters, DPLL frequency and bounds; adaptation thresholds, mu values, CTLE/VGA/ATT/DFE enablement and status; slicer/DAC/VDAC offsets; statistics match/counting state; and extensive analog override/status mirrors for TX/RX.

Lane 2 state represented here includes the digital ASIC-facing and override controls for lane/TX/RX paths, including TX voltage/current/PISO/ELECIDLE/driver enables and RX termination, AFE, CDR, VCO, EQ, adaptation, and detection controls. It also includes TX P-state and DCC state, RX P-state and calibration state, CDR/DPLL state, and adaptation setup state through reset control.

Most registers are 16-bit field layouts with explicit `RESERVED_*` masks where generated metadata reserves unused bits. Several registers expose full-width data or address fields, such as CR bank address/data, while many status/configuration fields are narrow bit ranges.

## Dependencies

This header segment depends structurally on the matching generated offset header, `dpcs_4_2_3_offset.h`; the mask/shift macros alone do not provide MMIO or indexed-register addresses. Repository include search shows `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes both the DPCS 4.2.3 offset header and this shift/mask header, making these macros part of the DCN 3.1.6 display resource register description.

Runtime dependencies live outside this chunk: AMD display register helpers perform the actual reads, writes, polling, and bitfield packing. This chunk is generated register metadata and should be treated as an ABI-like hardware contract for the DPCS 4.2.3 IP version.

## Risks

- Boundary risk: the chunk starts mid-definition for `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`, so its full field list requires the preceding chunk.
- Boundary risk: the chunk ends before `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS` fields, so lane 2 adaptation status coverage continues in the next chunk.
- Hardware ABI risk: changing a shift or mask can silently target the wrong CR4 lane bit and affect link bring-up, power sequencing, calibration, adaptation, or diagnostics.
- Repetition risk: lane 1 and lane 2 families are highly symmetric but not textually identical in chunk coverage. Manual edits can easily mix lane prefixes, P-state suffixes, or status/control masks.
- Access-semantic risk: names such as `STAT`, `STATUS`, `ACK`, `CAL_DONE`, `REQ`, `RESET`, `OVRD_EN`, and `RESERVED` imply read-only, latch, handshake, or reserved behavior, but the header does not encode access type.
- Range risk: callers must constrain source values before packing into narrow fields such as timing counters, DPLL bounds, CDR gains, adaptation thresholds, DFE taps, DAC controls, and analog override values.
- Version risk: related DPCS headers such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_2_sh_mask.h` contain similar CR4 lane layouts, but they are separate ASIC/IP contracts and are not interchangeable without comparing the paired offsets and masks.

## Unresolved Cross-Chunk References

- Lines before 82708 contain the start of `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`, including `RX_P1_ANA_AFE_EN` and `RX_P1_ANA_CLK_VREG_EN` shift definitions and likely the register comment.
- Lines after 85117 define `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ATT_STATUS` and continue lane 2 RX adaptation status and later lane 2 register families.
- Offset/base context is not in this `_sh_mask.h` chunk and must be resolved from `dpcs_4_2_3_offset.h` plus the consuming DPCS base definitions in DCN resource code.
- Reset values, legal enum meanings, timing units, calibration polling requirements, and read/write side effects are not visible in this generated field list.
