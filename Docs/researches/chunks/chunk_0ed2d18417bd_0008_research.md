# Chunk Research: chunk_0ed2d18417bd_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 16962-19459

## Scope and Shape

This chunk is a generated AMD DPCS ASIC register bitfield mask header slice. It contains only C preprocessor constants, not executable functions, types, storage, or inline helper logic. The exported API is the macro namespace itself: each visible hardware register field is represented by `__SHIFT` and, when generated for that field, `_MASK` constants.

The slice contains 2,100 `#define` lines across 399 visible register-name groups. It covers the tail of the `DPCSSYS_CR0_RAWLANE3` digital PMA/PCS lane definitions, then a large repeated `DPCSSYS_CR0_RAWAONLANE{0,1,2,3}` always-on analog lane schema, and finally the beginning of `DPCSSYS_CR0_RAWAONLANEX` generic-lane schema. Macro values are mostly 16-bit register field masks using `...L` hex constants, with bit positions encoded as small hex shift constants.

## API Surface

The core macro contract is:

- `DPCSSYS_CR0_<register>__<field>__SHIFT`: bit offset for a named field inside a 16-bit DPCS register.
- `DPCSSYS_CR0_<register>__<field>_MASK`: field mask for extracting or composing that field.
- Register group comments of the form `//DPCSSYS_CR0_<register>` act as generated anchors but are not consumed by the C preprocessor.

The first visible family, lines 16962-17227, exports `RAWLANE3` PMA/PCS/CTL field masks:

- PMA retune handshake: `DIG_PMA_XF_LANE_RTUNE_CTL__LANE_RTUNE_REQ` and `DIG_PMA_XF_SUP_PMA_IN_1__RTUNE_ACK`.
- MPHY/PMA override controls: PWM word clock/data/clock, RX termination, PWM enable, PWM clock select, async enable, and IQ phase adjust override.
- TX control fields: TX FSM wait time, per-power-state RX-detect allowance, TX clock enable/select, async beacon wait, DCC continuous status, and OCLA/UPCS debug enable fields.
- RX control fields: RX CTL FSM enable, rate change in P1, loss-of-signal mask counters, data enable override counters, off-cancel/adapt continuous status, and RX UPCS OCLA fields.
- ATE/PCS transfer override fields: RX/TX rate, width, P-state, low-power detect, loopback, master MPLL selection/state/override, detect-RX request, voltage/current boost, TX beacon, async data, VCO/reference load override values, RX valid override, and TX data/async override.

The next complete repeated schema appears for `RAWAONLANE0` at lines 17228-17724, `RAWAONLANE1` at lines 17726-18222, `RAWAONLANE2` at lines 18224-18720, and `RAWAONLANE3` at lines 18722-19218. Each lane exports the same broad register set:

- AFE, DFE, phase, reference, IQ, and adaptation observation/configuration fields such as `AFE_ATT_IDAC_OFST`, `AFE_CTLE_IDAC_OFST`, `RX_ADPT_IQ`, `RX_ADAPT_FOM`, DFE phase/data/bypass/error offsets, `RX_PHSADJ_*`, and `RX_IQ_PHASE_ADJUST`.
- MPLL and power state status/control fields such as `MPLLA_COARSE_TUNE`, `MPLLB_COARSE_TUNE`, `INIT_PWRUP_DONE`, `LANE_CMNCAL_MPLL_STATUS`, `LANE_CMNCAL_RCAL_STATUS`, `MPLL_DISABLE`, and `MPLL_BG_CTL`.
- RX adaptation values and controls including ATT, VGA, CTLE, DFE taps 1-5, adaptation done, eight full-width `ADPT_CTL_*` registers, and two fast flag registers for calibration/adaptation shortcuts.
- RX/TX disable and signal detect controls: `TXRX_OVRD_IN`, `RX_LOS_MASK_CTL`, `RX_SIGDET_FILT_CTRL`, `RX_SIGDET_CAL`, signal detect HF/LF code registers, signal detect output override/input mirrors, and signal detect configuration counters.
- RX analog override outputs: SQ threshold/response/weakkeep/invert/enable, vrefgen enable, SQ out, termination ACDC/enable, and LF/HF signal detect enables.
- Calibration code outputs: IOFF, ICONST, VREFGEN, and RX DCC calibration code families for ICM/IDF/QCM/QDF banks 0 and 1.
- TX DCC bank access and control: `TX_DCC_BANK_ADDR`, `TX_DCC_BANK_DATA`, `TX_DCC_CONT`, and `TX_DCC_CONFIG`.
- Firmware-visible config fields: `FW_MM_CONFIG`, `FW_ADPT_CONFIG`, and `FW_CALIB_CONFIG`.
- Lane mode override/status fields: `LANE_XCVR_MODE_OVRD_IN` and `LANE_XCVR_MODE_IN`.

The final visible family begins `RAWAONLANEX` at line 19220 and proceeds through the start of `DIG_FAST_FLAGS_2` at line 19459. This generic-lane or lane-X schema mirrors the beginning of the per-lane always-on register set: AFE/DFE offsets, adaptation observations, coarse MPLL tuning, power-up done, RX adaptation fields, fast flags, DFE taps, slicer controls, common calibration status, adaptation control registers, MPLL disable, and the start of fast flag register 2.

## Control Flow

There is no runtime control flow in this chunk. Consumers create control flow elsewhere by choosing a register address, reading or writing the hardware register, and applying these macros for bit extraction or bit composition. The closest visible control-flow semantics are encoded as hardware state-machine and handshake fields:

- `LANE_RTUNE_REQ` and `RTUNE_ACK` represent a request/acknowledge hardware handshake for retuning lane 3.
- TX and RX FSM enable/status fields gate hardware state machines, not C execution.
- Continuous calibration/adaptation enable/status fields describe hardware loops such as TX DCC, RX DCC, RX adaptation, off-cancel, VPHUD/VREF, signal detect, and startup calibration.
- Override-enable fields typically pair with override-value fields, implying external driver code must set the value and enable bits coherently.

## State Model

The chunk models hardware register state at bitfield level. All state is external to this header and lives in DPCS/PHY hardware registers. Important state classes visible here include:

- Lane 3 PMA/PCS state: retune request/ack, RX/TX PCS override values, TX/RX FSM control bits, debug/OCLA enables, loopback, RX valid override, MPLL master override, and VCO/reference load override values.
- Per-lane always-on analog state for lanes 0-3: analog front-end offsets, DFE offsets and tap adaptation values, slicer controls, RX phase/IQ adjustment, adaptation completion, calibration status, signal detect thresholds/codes, vref and termination enables, RX/TX disable overrides, firmware calibration/config words, and lane transceiver mode.
- Generic-lane `RAWAONLANEX` state: a template-like version of the same analog/adaptation/control fields, but this chunk stops before completing the `FAST_FLAGS_2` masks and before showing any later `RAWAONLANEX` registers.

Most fields are 1-bit enables/status flags or compact numeric fields. Common mask widths include 1-bit flags (`0x0001L`, `0x0002L`, etc.), 2-4 bit mode or control values, 5-13 bit adaptation/calibration codes, and full 16-bit data/control words (`0xFFFFL`). Many `DATA__SHIFT` fields rely on a reserved-field mask rather than a generated explicit `DATA_MASK`, so consumers must not assume every shifted field in this header has a matching data mask in the same visible block.

## Dependencies and Integration

This chunk has no local includes or direct references to C symbols. Its real dependencies are naming and generation contracts shared with adjacent AMD DPCS register headers:

- Address/offset macros for these register names are expected elsewhere, typically in the matching `*_offset.h` or address header. This `*_sh_mask.h` chunk only supplies bit positions and masks.
- Driver code must pair these masks with AMD DRM register access helpers/macros outside this file. The chunk itself does not define read/write helpers.
- The macro names are ASIC-version-specific through the `dpcs_4_2_3` path and `DPCSSYS_CR0_` namespace. Consumers should not reuse these definitions for other DPCS revisions unless the address and bitfield layout match.
- The repeated lane schemas depend on exact textual lane suffixes: `RAWAONLANE0`, `RAWAONLANE1`, `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX`. Any code that constructs names mechanically must distinguish concrete lane instances from the generic `LANEX` form.

## Risks and Edge Cases

- Chunk-boundary incompleteness: line 16962 starts inside the `DPCSSYS_CR0_RAWLANE3_DIG_PMA_XF_LANE_RTUNE_CTL` group whose comment anchor is on line 16961, outside this chunk. Line 19459 ends inside `DPCSSYS_CR0_RAWAONLANEX_DIG_FAST_FLAGS_2`; the remaining masks for that register continue after this chunk.
- Generated macro consistency risk: this file is likely machine-generated, so manual edits would risk breaking strict register-spec alignment. The repeated lane blocks should remain byte-for-byte pattern-compatible except where hardware intentionally differs.
- Field-width assumptions: some `DATA__SHIFT` fields have no visible `DATA_MASK`, especially simple data registers such as firmware/config/DCC data-style registers. Callers need to use available masks or hardware documentation rather than deriving masks casually.
- Reserved bits are heavily represented. Driver writes must preserve or correctly program reserved fields according to the hardware programming guide; using `_MASK` constants blindly for whole-register writes could set reserved bits.
- Override pairs are easy to misuse. Many fields are named `*_OVRD_VAL` and `*_OVRD_EN`; setting one without the other may have no effect or may force unintended analog/PCS behavior.
- Debug/test controls are mixed with normal controls. ATE, OCLA, loopback, fast calibration flags, and firmware calibration/config fields can affect link bring-up and signal integrity if used outside intended sequences.

## Unresolved Cross-Chunk References

- Previous chunk: the `RAWLANE3_DIG_PMA_XF_LANE_RTUNE_CTL` comment anchor at line 16961 and earlier `RAWLANE3_DIG_PMA_XF_RX_PMA_IN` fields are immediately before this chunk. Any merged report should connect this slice to the preceding RAWLANE3 PMA transfer register sequence.
- Next chunk: `RAWAONLANEX_DIG_FAST_FLAGS_2` is incomplete at line 19459. The rest of its mask definitions, plus any following `RAWAONLANEX` always-on analog registers, must be resolved from the next chunk before treating the generic-lane schema as complete.
- Whole-file context: address definitions, include guards, generator provenance, and consumers of these macros are outside this chunk. The final per-file report should cross-reference the corresponding offset/address header and AMD DRM register access sites if available elsewhere in the repository research.
