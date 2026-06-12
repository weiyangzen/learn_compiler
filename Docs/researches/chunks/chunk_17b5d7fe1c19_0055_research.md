# Chunk Research: chunk_17b5d7fe1c19_0055

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 133928-136141

## Scope

This chunk is the final generated-header slice of `dpcs_4_2_3_sh_mask.h`. It contains only preprocessor field-shift constants for AMD DPCS/C20 PHY registers. There are no functions, structs, enums, storage objects, masks, or executable statements in this range.

The range contains 1,623 `#define` lines, all ending in `__SHIFT`, and 584 comment lines that label register groups and address blocks. It starts in the middle of `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_CREG02`, runs through raw lane TX/RX PCS/FW/PMA/FSM and always-on TX/RX calibration/adaptation register fields, then defines two `PIPE1_UPCSLANE_PIPE_LPC_PHY` address blocks for lane 0 and lane 1. The chunk ends at the file-level `#endif`.

## APIs And Data Defined

The exported API is a set of macro constants with the generated form:

- `C20_PHY_<block>_<register>__<field>__SHIFT`

Each macro gives the bit position of a field within a hardware register. Consumers combine these shift constants with matching register offsets and field masks from related generated headers when constructing register read/modify/write values.

Major macro families in this chunk:

- `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_*`: RX analog control-register field shifts for CREG02 tail through CREG11, plus reserved override registers. Fields include RX phase detector selection, signal detect, DFE/deserializer/loopback enables, loopback clock, ATB measurement/calibration controls, RX termination, VCO/VREG controls, shorting, fast start, VREF/regref overrides, squelch, PWM, slicer/scope ranges, and reserved fields.
- `C20_PHY_CR1_RAWLANEX_DIG_TX_PCS_XF_*`: TX PCS lane and PCS interface fields. These cover loopback enables, lane link number, reset/request handshakes, power state, low-power detect, data enable, inversion, clock ready, beacon/MPLL enable, master MPLL states, DETRX, deskew, recalibration force/skip, context selection, ACK/DETRX result, and TX context configuration such as rate, width, MPLLB select, VREG bypass, boost, DCC, term control, and unique ID.
- `C20_PHY_CR1_RAWLANEX_DIG_TX_FW_XF_*`, `TX_IRQ_CTL_*`, `TX_CTL_*`, and `TX_PMA_XF_*`: TX firmware and PMA interface shifts. These expose firmware reset/request/rate/MPLL handshakes, TX interrupt masks/enables/status/clear fields, controller FSM controls, clocks, off-channel continuation status, rate IRQ ACK, termination code, firmware power-up done, MPLL restart calibration controls, TX lane PMA override/input/output paths, RTUNE controls, and supervisor request fields.
- `C20_PHY_CR1_RAWLANEX_DIG_RX_PCS_XF_*`: RX PCS interface shifts. Fields cover reset/request, power state, data enable, polarity inversion, CDR SSC, adaptation request/in-progress, IQ and VDAC margining, margin error clear, recalibration force/skip/bank select, loopback selection, context selection, ACK, RX equalization context fields, CDR/VCO config, RX rate/width, signal-detect thresholds, term control, DCC bypass, clock bypass, continuous adaptation/off-channel continuation, and unique ID.
- `C20_PHY_CR1_RAWLANEX_DIG_RX_FW_XF_*`, `RX_IRQ_CTL_*`, `RX_CTL_*`, and `RX_PMA_XF_*`: RX firmware, interrupt, controller, and PMA shifts. These include firmware reset/request/rate/width/DFE/adaptation controls, adaptation ACK/FOM, TX pre/main/post direction hints, RX clock enables/resets, RX interrupt masks/enables/status/clear fields for reset/request/rate/pstate/adapt/margin events, termination/off-channel/adaptation status and mode, PPM drift, CDR detector status, PMA misc controls, phase adjust and IQ margin controls, margin status/error, FSM controls, rate IRQ ACK, IQ code read/write/update fields, and RX PMA ACK/rate/PLL-state signals.
- `C20_PHY_CR1_RAWLANEX_DIG_FSM_*`: firmware state-machine and debug shifts. This family covers FSM override/jump/control, breakpoints, address/status monitors, firmware stage and scratch registers, CR lock, debug registers, fast support flags, fast TX/RX startup/power/adaptation controls, many skip-calibration switches for TX/RX DCC, AFE, DFE, IQ, phase, VGEN, signal detect, margining, and RX calibration status.
- `C20_PHY_CR1_RAWLANEAONX_DIG_TX_*`: always-on TX firmware/calibration shifts. These cover TX firmware states, SRAM recording controls and counters, CCA loop/wait counters, startup/continuous algorithm controls, fast flags, HP protection and lane transceiver mode overrides, initial power-up done, MPLLA/MPLLB DCC control/full/half banks 0-3, per-bank and aggregate calibration done fields, DCC code readouts, calibration bank select, and raw TX input.
- `C20_PHY_CR1_RAWLANEAONX_DIG_RX_*`: always-on RX calibration/adaptation shifts. These define startup calibration/adaptation and continuous algorithm controls, fast flags, VGEN/signal-detect/AFE/RX reference offsets, DFE and VDAC offsets, CTLE/VGA/ATT IDAC offsets, VDAC range selection, RX DCC/IQ calibration banks 0-3, calibration done/bank select/code readouts, IQ control and limits, adaptation error/slicer mode, adaptation result banks for ATT/VGA/CTLE/DFE/IQ/reference error, adaptation done, TX EQ direction polarity and thresholds, generic `ADPT_CTL_0` through `ADPT_CTL_28`, IQ margin range, CDR detector/recovery controls, override/input/output fields, and RX PMA override outputs.
- `C20_PHY_LANE0_PIPE1_UPCSLANE_PIPE_LPC_PHY_*` and `C20_PHY_LANE1_PIPE1_UPCSLANE_PIPE_LPC_PHY_*`: two repeated LPC PHY message-bus address blocks. Each lane block defines RX margin controls, elastic-buffer and RX control fields, TX deemphasis/preset/FS/LF/margin/swing fields, HDP TX equivalents, common encode/decode bypass, C20 VDR indirect write/read address/data byte fields, custom SERDES/HDMI rate and width fields, LFPS control, debug address/value fields, TX EQ override fields for G1/G2/HDP, recalibration bank/force/skip controls, deskew controls, and recalibration/deskew override enables.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is generated declaration order:

1. Finish the already-open RX analog CREG02 group and define CREG03-CREG11/OVRD shift fields.
2. Define raw lane TX PCS, TX firmware, TX interrupts, TX controller, and TX PMA field shifts.
3. Define raw lane RX PCS, RX firmware, RX interrupts, RX controller, and RX PMA field shifts.
4. Define raw lane firmware FSM, debug, fast-path, and skip-calibration shifts.
5. Define always-on TX and RX firmware/calibration/adaptation shifts.
6. Define lane 0 and lane 1 `PIPE1_UPCSLANE_PIPE_LPC_PHY` message-bus field shifts.
7. Close the header guard with `#endif`.

Actual sequencing requirements, polling loops, delays, and lock ordering are not represented here; they live in the driver code and hardware programming model that consume these macros.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers, allocate memory, change driver state, or take locks.

The constants indirectly affect hardware state whenever included code shifts values into DPCS/C20 PHY registers. The affected hardware surfaces include RX analog enablement and measurement, TX/RX PCS-FW-PMA handshakes, lane loopback and link-numbering controls, MPLL and clock readiness state, TX/RX interrupt status/clear paths, equalization and adaptation controls, margining, CDR and DCC calibration, deskew, recalibration banking, VDR indirect access, and per-lane PIPE/LPC PHY controls.

Because these are `__SHIFT` values only, field width and bit-mask information must come from matching `__MASK` macros or helper metadata elsewhere. This chunk alone identifies bit start positions but not allowed values, reset values, access type, or write-one-to-clear behavior.

## Dependencies

Visible and inferred dependencies:

- This header depends on the C preprocessor. The macros become globally visible in every translation unit that includes the file.
- Consumers need the corresponding DPCS 4.2.3 register offset/address definitions to select the correct register before applying these field shifts.
- Consumers also need matching field masks. This specific file slice exposes no `__MASK` defines, so any read/modify/write helper must source masks from another generated location or derive them from separate metadata.
- The macro names encode ASIC-family and hardware-block contracts: `C20_PHY`, `CR1`, `RAWLANEX`, `RAWLANEAONX`, `LANE0/1`, `PIPE1`, `UPCSLANE`, `LPC_PHY`. Callers must use the constants with the matching hardware instance and address block.
- The repeated lane 0/lane 1 LPC PHY blocks depend on a shared register layout with instance-specific macro prefixes. Consumer code may select lane-specific names directly or through generated register tables.
- The correctness of this generated header depends on AMD's hardware register database. The local source does not prove that any shift value matches silicon documentation.

## Risks And Invariants

- Boundary risk: the chunk starts at line 133928 in the middle of `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_CREG02`. Earlier fields of CREG02, plus CREG00-CREG01, are outside this report.
- Boundary risk: this chunk ends at the file-level `#endif`; there are no following field definitions in this file, but the include guard opening and earlier file context are outside the requested range.
- Every visible definition is a shift macro. A tool that expects paired masks in the same header will fail or must resolve masks elsewhere.
- Register fields are densely packed into 16-bit-looking register layouts, with many shifts in the `0x0` through `0xf` range and reserved fields marking unused bit ranges. Off-by-one or wrong-width use in consumer code could overlap adjacent hardware controls.
- Many override fields follow a value plus `*_OVRD_EN` pattern. Setting an override value without the corresponding enable, or enabling an override with a stale value, can produce misleading driver behavior.
- Interrupt status and clear macro names are similar, especially in TX/RX IRQ control groups. Mixing status and clear register fields can drop interrupts or leave IRQs stuck.
- TX and RX PCS/FW/PMA groups share many names such as `RESET`, `REQ`, `ACK`, `PSTATE`, `LPD`, `RATE`, `WIDTH`, `MPLL`, and recalibration fields. Prefix accuracy is critical because a visually similar macro can target a different interface boundary.
- Lane 0 and lane 1 LPC PHY blocks are nearly identical. Generated-name mistakes or hand edits can silently program the wrong lane if instance prefixes are confused.
- Calibration and adaptation fields expose skip/fast/force controls for startup and continuous paths. Misuse can bypass required PHY calibration or mask real hardware readiness failures.
- Reserved-field shifts are exported like normal macros. Consumer code should not treat `RESERVED` fields as writable feature bits.

## Unresolved Cross-Chunk References

- `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_CREG02` begins before this chunk. The visible tail must be merged with earlier CREG02 fields to reconstruct the complete register layout.
- The file-level license, include guard opening, and all prior DPCS 4.2.3 register-field families are outside this range.
- Matching register offset/address macros for these shift constants are outside this chunk, likely in the companion DPCS 4.2.3 offset header.
- Matching mask definitions are not visible in this range and are not present as `__MASK` lines in the inspected file slice. Consumers need cross-file or generated metadata to determine field widths.
- Hardware behavior for CDR, DCC, adaptation, margining, interrupt clear semantics, VDR indirect access, and PIPE/LPC PHY sequencing is not encoded in this macro-only slice.
- Any per-file merged report should reconcile this final chunk with earlier chunks that define the same high-level `C20_PHY_CR1_*` and `C20_PHY_LANE*_PIPE1_*` register families.
