# Chunk Research: chunk_f44ad1de8b84_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 76277-78710

## Scope

This chunk is a generated AMD DPCS 4.2.2 ASIC register shift/mask header slice. It contains only C preprocessor constants and register-heading comments; there are no functions, structs, enums, executable statements, or local storage.

The requested range contains 2,079 visible `#define` directives under 355 visible register headings. It starts inside the `DPCSSYS_CR3_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK` register block, after the heading and earlier fields have already appeared before line 76277. It then covers:

- The remaining `DPCSSYS_CR3_RAWLANE3` interrupt, PMA/PCS transfer, MPHY, TX control, RX control, and ATE override field macros.
- Complete visible `DPCSSYS_CR3_RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` always-on lane digital register macro blocks from `DIG_AFE_ATT_IDAC_OFST` through `DIG_TX_DCC_CONFIG`.
- The beginning of the `DPCSSYS_CR3_RAWAONLANE3` always-on lane block, from `DIG_AFE_ATT_IDAC_OFST` through only the first `RX_DCC_CAL_ICM_CODE_0__RX_DCC_CAL_ICM_CODE__SHIFT` line.

The chunk is therefore a field-layout declaration slice, not a semantic unit. Both the first and last register groups are split across chunk boundaries.

## APIs And Data Defined

The public API is the generated macro naming contract for DPCS register bitfields:

- `DPCSSYS_CR3_<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `DPCSSYS_CR3_<REGISTER>__<FIELD>_MASK` gives the already-positioned mask for the same field.
- `//DPCSSYS_CR3_<REGISTER>` comments group related macros but are not C symbols.

Most masks are 16-bit hardware field masks represented with an `L` suffix, commonly `0x0000FFFFL` for full-register fields, byte masks such as `0x000000FFL` and `0x0000FF00L`, low-bit enable masks, or explicit `RESERVED_15_*` masks. Consumers must combine these field macros with register offset symbols from `dpcs_4_2_2_offset.h`, such as `ixDPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_TX_OVRD_OUT` and `ixDPCSSYS_CR3_RAWAONLANE0_DIG_FAST_FLAGS`.

Visible `RAWLANE3` API families include:

- IRQ mask, status, and clear fields for lane transceiver mode, RX phase-2 calibration request/disable, RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request events.
- PMA transfer/interface overrides for MPLLA/MPLLB enable, supervisor state, TX request/reset/beacon/async/data enable, RX request/reset/loopback/data enable, PMA ACK, RTUNE request/ACK, MPHY PWM/termination, and RX IQ phase-adjust map override.
- TX/RX control fields for TX FSM timing, RX-detect allow bits by P-state, TX clock selection, async beacon timing, DCC continuous status, OCLA/UPCS gates, RX FSM enable, rate-change behavior, LOS masking, RX data-enable override timing, and continuous offcan/adaptation status.
- PCS/ATE override fields for RX and TX rate, width, P-state, low-power disable, MPLL state/selection, async enable/data, RX/TX loopback, detect-RX request, voltage/current boost, LOS threshold, adaptation request/continuous controls, VCO/ref load override, RX valid, and TX data-enable override.

Visible `RAWAONLANE0..2` blocks repeat the same always-on lane API shape, and `RAWAONLANE3` begins the same shape. These blocks include:

- Analog/adaptation readback fields: AFE attenuation/CTLE IDAC offsets, RX adaptation IQ/FOM, DFE summer/phase/data/bypass/error offsets, even/odd reference levels, phase-adjust linear/map values, RX adaptation ATT/VGA/CTLE/DFE taps, adapt-done, slicer controls, and common calibration status.
- Calibration and fast-path control fields: `FAST_FLAGS`, `FAST_FLAGS_2`, MPLLA/MPLLB coarse tune and disable, MPLL/RCAL init/done status, adaptation control words `ADPT_CTL_0..7`, TX/RX disable override, LOS mask count, signal-detect filter controls, and RX statistics.
- RX PMA override/calibration fields: squelch threshold/response/weakkeep/invert/enable overrides, VREF generator, RX SQ output, termination AC/DC and enable overrides, LF/HF signal-detect overrides, signal-detect calibration thresholds, LF/HF calibration code registers, and VREF/IOFF/ICONST/VREFGEN calibration code fields.
- DCC and firmware/configuration fields: RX DCC calibration code banks, TX DCC bank address/data/continuous enable, MPLL bandgap control, signal-detect output override/input, firmware MM/adaptation/calibration config, lane transceiver mode override/input, RX signal-detect filter timing config, and TX DCC config.

## Control Flow

There is no runtime control flow in this chunk. The declaration order mirrors the generated hardware register layout:

1. Finish the previous `RAWLANE3` IRQ mask group.
2. Emit `RAWLANE3` interrupt, PMA/PCS interface, TX/RX control, and ATE override field constants.
3. Emit repeated `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` always-on lane constants.
4. Begin the corresponding `RAWAONLANE3` block and stop inside an RX DCC calibration register.

Runtime behavior happens only in code that includes this header and performs MMIO reads or writes. Typical consumers use AMD display register macros or token-pasting helpers to join a register offset, a `__SHIFT`, and a `_MASK` value, then isolate or update fields in a read/modify/write operation.

## State And Invariants

The state described here is hardware state layout, not software-owned mutable state. Important invariants visible in the chunk:

- Every complete non-reserved field should have a coherent shift/mask pair. A one-bit field shifted by `0xa`, for example, should use a `0x00000400L`-style mask; full 16-bit payload fields use `0x0000FFFFL`.
- Reserved fields are explicitly named and masked. They document unavailable bits and should normally be preserved by register update code.
- Repeated `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` register groups should stay structurally aligned. The partial `RAWAONLANE3` block appears to follow the same layout until the requested range ends.
- Override registers commonly pair a value field with a matching enable field, such as `*_OVRD_VAL` plus `*_OVRD_EN`. Software must treat those pairs as a combined hardware contract.
- Status and done fields such as `INIT_PWRUP_DONE`, `RX_ADAPT_DONE`, `LANE_CMNCAL_*_DONE`, `RX_PMA_SQ_OUT`, PMA ACK, and IRQ status bits represent hardware-observed state, not arbitrary writable flags.
- Calibration/configuration values for DFE, CTLE, DCC, VREF, signal detect, MPLL, and lane mode are compact hardware encodings. Their legal value meanings are not defined by this header.

## Dependencies

- The matching register offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; this chunk alone does not define MMIO addresses.
- The header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, which is the visible direct in-tree consumer of this generated DPCS 4.2.2 mask header.
- Register access depends on AMDGPU/DC display register helper macros outside this chunk. Those helpers decide whether a field is read-only, writeable, write-one-to-clear, or part of a read/modify/write sequence.
- Closely related generated headers, including `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dcn_4_1_0_sh_mask.h`, contain matching `DPCSSYS_CR3_RAWLANE3` and `RAWAONLANE*` field families. They are useful consistency references, but the DPCS 4.2.2 generated database is the authoritative source for this file.

## Risks

- The chunk starts mid-register. Lines before 76277 contain the `DPCSSYS_CR3_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK` heading and earlier IRQ mask fields, so a parser that treats line 76277 as a register start will lose context.
- The chunk ends mid-register at `DPCSSYS_CR3_RAWAONLANE3_DIG_RX_DCC_CAL_ICM_CODE_0`, with only one shift macro visible and the remaining shift/mask macros outside the range.
- A wrong shift or mask can compile cleanly while corrupting adjacent hardware bits, including reserved bits, IRQ masks, calibration controls, or override enables.
- The repeated lane structure makes copy/paste or generator drift subtle. A macro with the wrong lane prefix or field width can look plausible but target the wrong register block.
- Value/enable override pairs are easy to misuse. Enabling an override with a stale value, or writing a value without enabling it, can produce confusing PHY state during link training or diagnostics.
- Names such as `RX_PMA_SQ_CTRL_TRESH_OVRD_VAL` reflect generated spelling and should be treated as fixed API tokens. Manual spelling correction would break consumers unless all generated headers and call sites changed together.
- These are untyped preprocessor constants. The compiler cannot prevent mixing a `RAWAONLANE1` mask with a `RAWAONLANE2` shift or applying a `RAWLANE3` PMA field to an always-on lane register.
- Because this file is generated, manual edits risk being overwritten and may diverge from sibling generated DPCS/DCN headers.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR3_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK` is before line 76277, including its comment heading, shift fields, and earlier mask fields.
- Earlier `DPCSSYS_CR3_RAWLANE3` raw-lane definitions before the IRQ tail are outside this chunk.
- The `DPCSSYS_CR3_RAWAONLANE3` always-on lane block continues after line 78710, beginning with the rest of `DIG_RX_DCC_CAL_ICM_CODE_0` and then the remaining DCC, TX DCC, firmware/configuration, lane mode, and signal-detect fields that are visible for lanes 0-2 in this chunk.
- The address-level register definitions for all visible fields are in `dpcs_4_2_2_offset.h`, not in this shift/mask slice.
- The semantic meaning of calibration values, adaptation codes, P-states, lane modes, signal-detect thresholds, DCC banks, and MPHY PWM controls comes from AMD hardware documentation and driver call sites outside this generated header.
