# Chunk Research: chunk_4d94f468c828_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`  
Line range: 46364-48809

## Scope

This chunk is a generated ASIC register shift/mask slice for the DPCS 3.1.4 `dpcssys_cr2_rdpcstxcrind` address block. It contains C preprocessor constants only: no functions, structs, enums, storage definitions, includes, or executable statements.

The exported surface is a dense set of `#define` macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. The line range contains 2,142 visible `#define` lines: 1,072 shift constants and 1,070 mask constants across 299 distinct register macro bases. The imbalance is from chunk boundaries: line 46364 is the final mask for a register that started before the chunk, while lines 48806-48808 are shifts whose matching masks are after the chunk.

Major visible macro families:

- `DPCSSYS_CR2_RAWAONLANE3_*`: tail of lane 3 always-on raw lane digital field definitions.
- `DPCSSYS_CR2_RAWAONLANEX_*`: generic/repeated always-on raw lane digital field definitions.
- `DPCSSYS_CR2_SUPX_*`: generic/repeated supervisor/common PLL, reference, bandgap, prescaler, RTUNE, and analog override/status field definitions.
- `DPCSSYS_CR2_LANEX_*`: generic/repeated lane ASIC override/status and TX power-control field definitions.

The chunk starts in the tail of `DPCSSYS_CR2_RAWAONLANE3_DIG_INIT_PWRUP_DONE` and ends inside `DPCSSYS_CR2_LANEX_DIG_TX_LBERT_CTL`. The next register, `DPCSSYS_CR2_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0`, begins immediately after this range.

## APIs And Data Defined

There are no callable APIs. The API contract is compile-time availability and numeric correctness of register field constants used by AMD display/DPCS register helpers and generated register tables.

Visible register-field categories:

- RX adaptation and equalization fields for `RAWAONLANE3` and `RAWAONLANEX`: ATT/VGA/CTLE adaptation values, DFE tap values, RX slicer controls, phase adjustment, adaptation done/status placeholders, and FOM/IQ-related fields.
- Fast calibration/bring-up flags: `FAST_FLAGS` and `FAST_FLAGS_2` expose many one-bit controls for startup calibration, RX adaptation, AFE/DFE calibration, VCO wait/calibration, continuous calibration/adaptation, DCC, VPHUD/VREF, signal detect, TX RXDET, and RTUNE skip behavior.
- Calibration and status fields: common MPLL and RCAL init/done status, RX LOS masking, signal-detect filter controls, signal-detect calibration/HF/LF codes, VREF generator enable, IOFF/ICONST/VREFGEN codes, RX DCC I/Q code registers, and TX DCC bank/control fields.
- Override/ASIC observation fields: RX/TX disable overrides, RX override output groups, signal-detect output override/input, lane transceiver mode override/input, firmware adaptation/calibration config, and raw ASIC input/output mirrors.
- `SUPX` common block fields: reference clock override, MPLLA/MPLLB divided/HDMI clock overrides, MPLLA/MPLLB override inputs, SSC peak/stepsize fields, charge pump and gain-stage overrides, supervisor and prescaler overrides, level overrides, ASIC input mirrors, bandgap and analog prescaler/RTUNE controls, MPLL power-control overrides/status/timers/calibration, SSC spread type, clock/reset power-up timers, RTUNE configuration/status/set values, and analog override outputs/status.
- `LANEX` lane-level fields: lane loopback/ACJTAG override, TX ASIC override inputs and outputs, RX ASIC override inputs/outputs, RX equalization and CDR/VCO ASIC inputs, OCLA enable bits, TX power-state programming for P0/P0S/P1/P2, TX power-up timing, TX DCC CR-bank/DAC access, TX clock alignment, and the beginning of TX LBERT control.
- Some register comments have no field macros in this window, such as `DPCSSYS_CR2_SUPX_DIG_IDCODE_LO`, `DPCSSYS_CR2_SUPX_DIG_IDCODE_HI`, `DPCSSYS_CR2_RAWAONLANE3_DIG_FW_MM_CONFIG`, and `DPCSSYS_CR2_RAWAONLANEX_DIG_TX_DCC_CONFIG`. They are generated register markers without visible field definitions in this chunk.

Most masks are 16-bit `L`-suffixed values, reflecting the apparent 16-bit indexed register field width in this DPCS block. A few fields consume the full register payload with `0xFFFFL`; many others are narrow status/control bits with paired reserved masks.

## Control Flow

There is no runtime control flow in this source range. Source order is the only structure:

1. Tail of `RAWAONLANE3` always-on lane digital fields.
2. Complete visible `RAWAONLANEX` generic always-on lane digital field pattern.
3. `SUPX` supervisor/common PLL and analog support fields.
4. `LANEX` generic lane ASIC override/status fields and the start of TX power-control fields.

The implied consuming flow is outside this header:

1. A DPCS 3.1.4 source includes this shift/mask header with the matching offset/header files.
2. Register helper macros token-paste register and field names to locate the `__SHIFT` and `_MASK` constants.
3. Read/modify/write helpers clear the field using `_MASK`, shift the input value using `__SHIFT`, and write the resulting value to the DPCS indexed register address.
4. Hardware state changes in RX/TX lane adaptation, calibration, PLL, supervisor, RTUNE, power, test, or override logic.

## State And Data Effects

The chunk has no software state and performs no direct reads or writes. It describes hardware state that other driver code may read or program.

Important hardware state represented here includes:

- RX adaptation state: attenuation, VGA, CTLE boost/pole, DFE taps 1-5, slicer controls, IQ/phase-related fields, and adaptation control words.
- Calibration state: MPLL/RCAL init/done flags, signal-detect calibration values, RX DCC calibration codes, TX DCC bank/DAC access, VREF/IOFF/ICONST values, and RTUNE set/status values.
- Bring-up shortcuts and bypasses: `FAST_*` flags can skip or accelerate RX/TX calibration, VCO waits, continuous calibration, signal-detect calibration, and TX RTUNE behavior.
- Override state: many `*_OVRD_IN`, `*_OVRD_OUT`, and `*_ASIC_IN` fields expose override enable/value pairs or hardware-observed mirrors for clocks, resets, PLL parameters, lane modes, RX/TX analog controls, signal-detect behavior, and power sequencing.
- Common PLL/supervisor state: reference clock selection, MPLLA/MPLLB controls, SSC peak/stepsize, charge pump parameters, supervisor level/prescaler controls, bandgap controls, MPLL power-control status/timers/calibration, and analog override outputs.
- Lane power/test state: TX P-state enables/resets/data/RXDET/VBOOST/DCC-comp calibration, TX power-up timers, clock alignment FIFO controls, OCLA observation enable, and LBERT mode/error/pattern fields.

Several fields look status-like or handshake-like by name, including `*_DONE`, `*_INIT`, `*_STAT`, `*_ACK`, `*_IN`, and `*_ASIC_IN`. Several fields look write-control or clear/trigger-like by name, including override enables, resets, `REQ`, `CTRL_UPD`, `RANGE_UPD`, and `TRIGGER_ERR`. The header does not encode access type, reset value, polling requirements, or side effects.

## Dependencies And Integration

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`. It provides addresses such as `ixDPCSSYS_CR2_RAWAONLANE3_DIG_RX_ADPT_ATT` at `0x4317`, `ixDPCSSYS_CR2_RAWAONLANEX_DIG_AFE_ATT_IDAC_OFST` at `0x7000`, `ixDPCSSYS_CR2_SUPX_DIG_IDCODE_LO` at `0x8000`, and `ixDPCSSYS_CR2_LANEX_DIG_ASIC_LANE_OVRD_IN` at `0x9000`.
- This header is protected by `_dpcs_3_1_4_SH_MASK_HEADER`; the include guard and license are outside this chunk.
- Consumers depend on AMD register access helpers that combine register offsets with these masks and shifts, commonly through generated register-list structures and `REG_GET`/`REG_SET`/`REG_UPDATE`-style macros.
- The visible `CR2` register names are part of a larger repeated DPCS pattern. Earlier CR0/CR1 blocks and later display-decoder/DCIO blocks are outside this chunk.
- Correct semantics depend on the hardware register database that generated this file. This chunk exposes field positions and masks, but not reset values, legal value ranges, access permissions, timing, or hardware sequencing constraints.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any wrong shift or mask can silently program the wrong hardware bits while still compiling.
- Shift/mask pairs must remain synchronized by exact base name. The chunk-local pair check is intentionally incomplete at both boundaries: line 46364 has a mask without its shift, and lines 48806-48808 have shifts without their masks.
- Reserved masks are part of the generated contract. Consumers should not infer that reserved bits are safe to write merely because masks are present.
- The `RAWAONLANE3` and `RAWAONLANEX` blocks are similar but not identical in naming scope. Human edits could accidentally mix instance-specific lane 3 macros with generic lane-X macros.
- The `SUPX` MPLLA/MPLLB blocks are heavily mirrored. Copy/generator drift between A and B PLL definitions would create topology- or clock-source-specific failures.
- Many override registers pair value bits with enable bits. Setting a value mask without the matching enable mask, or vice versa, can leave hardware under firmware/default control or unexpectedly force analog state.
- Status/handshake fields such as calibration done, power-control status, DAC ACK, ASIC input mirrors, and override outputs should be treated as observations unless the consuming register spec says otherwise.
- Power, reset, clock, VCO, DCC, VREF, and RTUNE controls can affect physical link stability. Incorrect use downstream may cause link training failures, blank displays, intermittent signal detect, or power sequencing faults.
- `TX_PWRCTL_TX_PSTATE_*` fields encode repeated P-state behavior, but P2 adds `TX_P2_ALLOW_VBOOST` and shifts the DCC-comp calibration field compared with P0/P0S/P1. Consumers must not blindly reuse a P0/P1 mask layout for P2.
- The line range cuts off inside `TX_LBERT_CTL`, so local validation cannot prove that register's full mask set from this chunk alone.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR2_RAWAONLANE3_DIG_INIT_PWRUP_DONE__RESERVED_15_2__SHIFT` is before line 46364; this chunk only contains its `_MASK`.
- Earlier `RAWAONLANE3` fields, including AFE/DFE offset, RX IQ/FOM, phase, MPLLA/MPLLB coarse tune, and the start of `INIT_PWRUP_DONE`, are in the previous chunk.
- `DPCSSYS_CR2_LANEX_DIG_TX_LBERT_CTL__TRIGGER_ERR_MASK`, `__PAT0_MASK`, and `__RESERVED_15_15_MASK` are after line 48809.
- The following RX power-control register family starts at `DPCSSYS_CR2_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0` after this chunk and is needed to complete the generic lane TX/RX power-control picture.
- Actual call sites, register helper implementations, legal field values, and hardware side effects are outside this generated shift/mask chunk.
