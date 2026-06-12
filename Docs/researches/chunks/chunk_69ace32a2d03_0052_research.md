# Chunk Research: chunk_69ace32a2d03_0052

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 125900-128564

## Scope

This chunk is generated DPCS 4.2.3 register metadata. It contains preprocessor `#define` constants for bitfield shift positions, not executable C code. Within the requested range there are 2012 `__SHIFT` definitions across about 653 register-field groups, all under the C20 PHY CR1 rawlane digital register namespace.

The range begins in the middle of the rawlane0 RX control block and ends in the middle of rawlane3 RX firmware crossbar input register definitions. No `__MASK` constants are present in this slice; consumers must pair these shift values with matching masks from other portions of the same generated header or related generated register macros.

## APIs And Exposed Contract

The public interface of this chunk is a large set of C preprocessor constants named in the form:

`C20_PHY_CR1_RAWLANE<n>_<block>_<register>__<field>__SHIFT`

The definitions provide numeric bit offsets for use by AMD display/DPCS register helper code when packing, unpacking, or testing register fields. The chunk covers these main register families:

- `C20_PHY_CR1_RAWLANE0_DIG_RX_CTL_*`, `DIG_RX_PMA_XF_*`, and `DIG_FSM_*` tail definitions for lane 0. These include RX adaptation, margining, RX IRQ enables, PMA request/reset/ack overrides, FSM jump/breakpoint/status/debug registers, firmware scratch/debug registers, fast-mode bits, and skip-calibration toggles.
- Full `C20_PHY_CR1_RAWLANE1_DIG_TX_*`, `DIG_RX_*`, and `DIG_FSM_*` definitions for lane 1. This is the most complete lane in the chunk and includes PCS/FW/PMA crossbar fields, TX and RX IRQ control fields, TX/RX control/status fields, and lane FSM controls.
- Full `C20_PHY_CR1_RAWLANE2_DIG_TX_*`, `DIG_RX_*`, and `DIG_FSM_*` definitions for lane 2, mirroring the lane 1 layout with lane-number-specific macro names.
- Initial `C20_PHY_CR1_RAWLANE3_DIG_TX_*` and `DIG_RX_*` definitions for lane 3. The chunk covers lane 3 TX PCS/FW/IRQ/CTL/PMA groups and RX PCS groups through the start of `DIG_RX_FW_XF_IN_0`.

Representative field categories include:

- Link/lane control: `PSTATE`, `LPD`, `DATA_EN`, `INVERT`, `RATE`, `WIDTH`, `LANE_LINK_NUM`, `CNTX_SEL`, `MPLL_EN`, `MPLLA/MPLLB` state and selection fields.
- Loopback and training: `RX2TX_PAR_LB_EN`, `TX2RX_SER_LB_EN`, `DETRX_REQ`, `DETRX_RESULT`, deskew controls, recalibration force/skip controls, and CTLE/DFE/VGA/equalization settings.
- IRQ control: TX and RX IRQ masks, enables, status bits, and clear bits for reset, request, rate, pstate, adaptation, margining, term control, rtune, and lane mode events.
- RX adaptation and margining: adaptation mode/select/FOM/reference error fields, IQ/phase adjust fields, margin IQ/VDAC fields, margin status/error fields, and CDR/PPM status fields.
- FSM and firmware control: jump override, command start, breakpoint, memory address/status monitors, config stage, scratch/debug registers, CR lock, fast-path control, calibration skip bits, and calibration status.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated hardware-register ordering. Runtime behavior emerges when driver code includes this header and uses the constants in register read/modify/write helpers.

The implicit control sequence represented by the register families is:

1. Software or firmware selects rawlane-specific TX/RX/PCS/FW/PMA registers through matching offset macros.
2. Code writes or reads fields using these `__SHIFT` constants, usually with a matching mask macro.
3. Hardware state machines, PHY firmware, PCS/PMA crossbar handshakes, and IRQ logic interpret the resulting bit positions.

The FSM register groups expose control-flow hooks into hardware microsequencers, such as `FSM_JMP_ADDR`, `FSM_JMP_EN`, `FSM_CMD_START`, `FSM_OVRD_EN`, breakpoint enables, status bits, and many `FAST_*` or `SKIP_*` controls. These are hardware-side state-machine controls rather than C branches.

## State

The chunk defines symbolic access to hardware state but does not store state itself. The state represented by the fields includes:

- Per-lane TX state: PCS/FW/PMA request/reset/ack handshake state, power state, low-power detect, data enable, invert, beacon, MPLL enable/state, deskew, receiver-detect, loopback, rate/width/context configuration, term codes, and TX calibration status.
- Per-lane RX state: PCS/FW/PMA request/reset/ack handshake state, pstate/lpd/data/invert/CDR/adaptation/margin controls, RX context equalizer configuration, CDR/VCO/ref-load settings, signal-detect thresholds, term/DCC/bypass controls, IQ/phase/margin measurements, and RX calibration status.
- Per-lane IRQ state: masks, enable flags, latched event bits, and clear strobes for TX/RX rate/reset/request/pstate/adaptation/margining/term events.
- Per-lane FSM state: current state, command-ready, ALU flags, wait-counter state, register/memory lock bits, firmware config-stage bits, scratch/debug values, and skip/fast calibration mode bits.

Most registers appear to be 16-bit field maps, with many definitions reserving unused upper bit ranges through `RESERVED_15_*` fields.

## Dependencies

The direct include site found for this generated DPCS 4.2.3 shift/mask header is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes `dpcs/dpcs_4_2_3_sh_mask.h` alongside the matching DPCS offset header. The constants in this chunk depend on the offset header and AMD display register helper infrastructure to form actual MMIO accesses.

Visible generated peers and dependencies include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which should provide the register offsets corresponding to the register names used here.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`, which contains matching-looking C20 PHY CR1 rawlane field definitions for comparison; it is not a substitute for this DPCS 4.2.3 contract.
- Other chunks of this same header, which provide adjacent rawlane0/rawlane3 definitions and likely the remaining masks or fields not present in this exact slice.

No direct non-generated users of the sampled macro names were found outside generated headers and the broad include site. They may be consumed indirectly through register-list macros and generated register table initialization rather than by spelling each field macro directly in C code.

## Risks

- Field shifts are a hardware ABI. Any incorrect value silently targets the wrong hardware bit and can break link bring-up, power sequencing, calibration, interrupt handling, or margining.
- Lane 1 and lane 2 definitions are highly repetitive. Copy/paste or generator drift could produce lane-specific mismatches that are hard to notice in review because the names differ only by `RAWLANE<n>`.
- The chunk contains only `__SHIFT` definitions. Code that uses these values without the correct matching mask can corrupt reserved bits or adjacent fields.
- Many control fields override hardware or firmware behavior, including reset/request handshakes, PMA/PCS/FW crossbar inputs, FSM jumps, breakpoint controls, calibration skips, and fast-mode controls. Misuse can leave a lane in a stuck, uncalibrated, or falsely acknowledged state.
- Reserved fields are explicitly named. Treating reserved bit ranges as normal writable fields risks undefined hardware behavior.
- The range begins and ends mid-lane/mid-register-family. Automated consumers or reviewers must merge this with neighboring chunks before making file-level conclusions.

## Unresolved Cross-Chunk References

- Lines before 125900 contain the earlier rawlane0 TX/RX and RX control context that leads into the rawlane0 tail seen here.
- Lines after 128564 continue `C20_PHY_CR1_RAWLANE3_DIG_RX_FW_XF_IN_0`; this chunk ends after `RESET`, `REQ`, and `DELTA_IQ` shift definitions, before the full register group is visible.
- Remaining rawlane3 RX firmware, RX IRQ, RX control, RX PMA, and FSM definitions are outside this range.
- Matching `__MASK` definitions for the shift constants in this slice are not visible here and must be resolved from other generated sections before validating complete bitfield access.
- Exact higher-level call paths are unresolved because this generated header is included broadly by the DCN 3.1.6 resource path; individual field usage may be mediated through register-list macros rather than direct textual references to each field.
