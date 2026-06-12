# Chunk Research: chunk_61bf1ae61935_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 64604-67011

## Scope

This chunk is a generated C preprocessor register-field header slice for AMD DCN 4.1.0 ASIC registers. It contains only `#define` constants for bit shifts and masks; there are no functions, structs, enums, runtime branches, or direct register reads/writes in this range.

The chunk starts in the tail of the `AZF0INPUTENDPOINT7` Azalia/HD-audio input endpoint field definitions and then enters the `dpcssys_cr0_rdpcstxcrind` address block. Most of the range describes DisplayPort/PHY-related CR0 super/lane register fields for MPLL A/B clocks, analog support circuitry, RTUNE, lane 0 transmitter and receiver overrides, statistics, and analog TX override/status fields.

## APIs and Exports

The exported interface is a dense set of preprocessor macros following the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The visible macro families are:

- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_*`: endpoint 7 audio codec input pin capabilities and controls. This includes pin capabilities, unsolicited response controls, input pin sense, widget input enable, multichannel enable fields for channels 0-7, HBR response, channel allocation, hot-plug/audio enable, configuration default fields, LPIB snapshot/timer state, input status, and infoframe fields.
- `DPCSSYS_CR0_SUP_DIG_*`: digital CR0 support fields for reference clock overrides, MPLLA/MPLLB overrides, ASIC inputs, divided/HDMI clocks, SUP override input/output state, level overrides, PMA version, MPLL power-control state, spread-spectrum, RTUNE configuration/status, and digital-to-analog override outputs.
- `DPCSSYS_CR0_SUP_ANA_*`: analog CR0 support fields for prescaler, RTUNE, bandgap, vref generation, pre-regulators, MPLLAB misc/override/ATB/control registers, PMIX, and PLL control/timing/status.
- `DPCSSYS_CR0_LANE0_DIG_*`: lane 0 digital ASIC override and ASIC input/output fields, TX power-state/timing fields, DCC DAC controls, TX clock alignment, LBERT control, RX statistic match/control/count fields, and lane analog override/status views.

These macros are intended to be consumed by AMDGPU/DCN register access helper code that combines the register offset macros from companion headers with these shift/mask constants. The macros form a source-level ABI for driver code and generated register programming tables; changing names or values would break compile-time references or hardware bit extraction.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time substitution:

1. Driver code includes this header, usually alongside offset/register-list headers for the same ASIC generation.
2. Register helper macros or inline functions reference a field's `_MASK` and `__SHIFT` pair.
3. The compiler substitutes numeric bit positions and masks into register read/modify/write operations implemented elsewhere.

Within the file, the content is ordered by generated register blocks rather than by C dependencies. Each comment line names the next register, followed by all visible shift definitions for that register and then all masks for the same fields.

## State Modeled

Although the header has no C variables, it models hardware state layout:

- Audio input endpoint state: endpoint 7 pin capabilities, input presence/impedance sense, multichannel channel IDs/mute/enable state, hot-plug audio enable, unsolicited-response payloads, LPIB snapshots, activity status, and audio infoframe metadata.
- CR0 reference/MPLL state: reference clock selection/override, MPLLA/MPLLB enable, standby, frequency, fractional-N parameters, spread-spectrum peak/stepsize, charge-pump tuning, divided clocks, HDMI pixel/div clocks, lock/power timers, calibration, and PLL lock/status bits.
- Analog support state: prescaler and RTUNE controls, bandgap/vref controls, pre-vreg controls, MPLLAB control registers, PMIX selection, analog status bits, and analog override outputs.
- Lane 0 TX/RX state: loopback controls, TX request/pstate/rate/width/data enable, TX main/pre/post cursor controls, detect-RX and clock-ready overrides, resets, boost and transceiver mode controls, TX/RX acknowledgements, RX adaptation status, TX power-state settings, DCC DAC calibration/control, LBERT controls, RX pattern/statistic counters, TX analog clock/data/reset/rate/termination/equalization/DCC controls, and TX analog status.

Most DPCSSYS fields in this chunk are 16-bit masks with many `RESERVED_*` ranges. The earlier Azalia fields include 32-bit masks such as `0xFFFFFFFFL`, `0x80000000L`, and multi-byte channel/infoframe fields.

## Dependencies and Integration

This chunk depends on naming and value consistency with the rest of `dcn_4_1_0_sh_mask.h` and with companion generated register offset/address headers for DCN 4.1.0. The shift/mask constants are meaningful only when paired with the matching register address definitions and with the AMDGPU/DCN register access macros that know how to pack and unpack fields.

The `AZF0INPUTENDPOINT7` definitions are part of a repeated endpoint schema likely shared with adjacent endpoint chunks. The `DPCSSYS_CR0_*` definitions are part of a repeated PHY/clock/lane schema; lane 0 fields here likely correspond to similar lane 1+ groups elsewhere in the file. The A/B MPLL groups are intentionally duplicated with parallel names and masks, so consumers can select MPLLA or MPLLB while using the same field layout.

Visible dependencies are purely textual/preprocessor dependencies. There are no local includes, type references, or calls in this line range.

## Risks and Edge Cases

- Generated-header fragility: any shift/mask typo silently misprograms hardware fields. This is especially risky for power, PLL, analog, and lane TX fields because many adjacent bits have enable/override pairs.
- Reserved-bit exposure: the header defines masks for reserved ranges. Code using full-register writes must avoid treating reserved masks as safe writable fields unless hardware documentation explicitly permits it.
- Width mismatch risk: Azalia fields include 32-bit masks, while most DPCSSYS CR0 fields here use 16-bit masks. Consumers must use the correct register width and helper path.
- Repetition risk: MPLLA/MPLLB and lane override groups are nearly identical. Copy/paste or generator mapping errors can be hard to spot because the layouts intentionally mirror each other.
- Partial chunk boundary: this chunk begins and ends inside larger logical register families, so whole-file interpretation requires adjacent chunks.

## Unresolved Cross-Chunk References

- Lines 64604-64610 are the tail of `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`; the register comment and initial shift definitions are in the previous chunk.
- Several empty address block comments at lines 64765-64780 (`dscc`, `dscc_dispclk`, `dsccif`, `dsc_top`, `dwb_top`, `dwbcp`) likely correspond to blocks with no visible field definitions here or with definitions in other generated files/chunks.
- The `dpcssys_cr0_rdpcstxcrind` block begins at line 64783 and continues beyond this chunk. The current slice ends at line 67011 after the shift definitions for `DPCSSYS_CR0_LANE0_DIG_ANA_TX_OVRD_OUT_2`; the matching masks for that register start at line 67012 and are outside the requested range.
- The next register comment, `DPCSSYS_CR0_LANE0_ANA_TX_OVRD_MEAS`, appears after the requested end line and is not covered except as the next visible continuation point.
- Lane 0 naming suggests corresponding lane 1+ definitions may appear later and should be compared during merge to identify shared schemas and lane-specific differences.
