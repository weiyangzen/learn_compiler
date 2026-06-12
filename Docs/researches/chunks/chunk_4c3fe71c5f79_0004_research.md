# Chunk Research: chunk_4c3fe71c5f79_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`
Line range: 11657-15166

## Scope

This chunk is a generated-style AMD DCE 10.0 ASIC register bitfield header segment. It contains only C preprocessor `#define` constants, almost entirely paired `*_MASK` and `*__SHIFT` macros used by DRM/AMDGPU code to isolate and position fields in memory-mapped display, audio, hotplug, PLL, writeback, and interrupt registers.

The requested range starts inside the `PLL_CNTL` register field list and ends inside the `DISP_INTERRUPT_STATUS_CONTINUE5` register field list. Within the range there are 3,510 `#define` lines and 533 visible register-name groups.

There are no functions, structs, enums, storage definitions, includes, or conditional compilation blocks in this chunk.

## APIs And Data Surface

The API surface is the macro namespace exported by this header. Each macro follows the common AMD register-header pattern:

- `<REGISTER>__<FIELD>_MASK` gives the raw bit mask for a field.
- `<REGISTER>__<FIELD>__SHIFT` gives the low-bit shift for the same field.

Primary register families visible in this chunk include:

- PLL and PPLL controls: `PLL_CNTL`, `PLL_ANALOG`, `PLL_VREG_CNTL`, `PLL_UNLOCK_DETECT_CNTL`, `PLL_DEBUG_CNTL`, `PLL_UPDATE_LOCK`, `PLL_UPDATE_CNTL`, `PLL_XOR_LOCK`, `PLL_ANALOG_CNTL`, `VGA25/28/41_PPLL_*`, `DISPPLL_BG_CNTL`, `PPLL_DIV_UPDATE_DEBUG`, `PPLL_STATUS_DEBUG`, `PPLL_DEBUG_MUX_CNTL`, and `PPLL_SPARE*`.
- UNIPHY physical-layer controls: `UNIPHY_TX_CONTROL1` through `UNIPHY_TX_CONTROL4`, `UNIPHY_POWER_CONTROL`, `UNIPHY_PLL_FBDIV`, `UNIPHY_PLL_CONTROL1/2`, `UNIPHY_PLL_SS_*`, synchronization, BIST, debug, test-output, TMDP, and TPG registers.
- Display pipe and power gating controls: `DPG_PIPE_ARBITRATION_CONTROL*`, `DPG_WATERMARK_MASK_CONTROL`, `DPG_PIPE_URGENCY_CONTROL`, `DPG_PIPE_DPM_CONTROL`, `DPG_PIPE_STUTTER_CONTROL`, `DPG_PIPE_NB_PSTATE_CHANGE_CONTROL`, `DPG_PIPE_STUTTER_CONTROL_NONLPTCH`, repeater/debug/test registers.
- Azalia/HDA audio controller and codec registers: `AZROOT_*`, `AZENDPOINT_*`, `AZALIA_F0_*`, `AZALIA_F2_*`, global controller registers, CORB/RIRB DMA registers, stream descriptors, pin/converter controls, audio descriptors, GTC embedding/offsets, CRC controls, memory power controls, stream debug, and audio interrupt/status controls.
- Blender/writeback/converter controls: `BLND_CONTROL*`, `SM_CONTROL2`, `BLND_UPDATE`, `BLND_UNDERFLOW_INTERRUPT`, `BLND_V_UPDATE_LOCK`, `BLND_REG_UPDATE_STATUS`, `WB_ENABLE`, `WB_EC_CONFIG`, `CNV_MODE`, `CNV_WINDOW_*`, `CNV_UPDATE`, `CNV_SOURCE_SIZE`, `CNV_CSC_*`, `CNV_TEST_*`, `WB_DEBUG_CTRL`, `WB_DBG_MODE`, `CNV_INPUT_SELECT`, and `WB_SOFT_RESET`.
- DC front-end, hotplug, scratch, and interrupt status registers: `DCFE_*`, `DCFEV_*`, `DCFEV_DMIFV_*`, `DC_HPD_*`, `DCO_SCRATCH*`, `DCE_VCE_CONTROL`, `DISP_INTERRUPT_STATUS`, and continuation registers `DISP_INTERRUPT_STATUS_CONTINUE` through the beginning of `DISP_INTERRUPT_STATUS_CONTINUE5`.

Representative fields expose hardware control/status semantics such as PLL reset/power-down/lock/calibration, pre-emphasis and voltage swing, PLL spread-spectrum settings, UNIPHY test/debug state, HDA stream buffer positions and command rings, codec converter formats and channel mappings, audio presence and format-change status, writeback/conversion CSC matrix terms, HPD RX/connection state, and display interrupt bits for CRTC, DIG, AUX, HPD, underflow, vertical-line, vertical-blank, external timing sync, writeback scaler, and buffer-manager events.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is created by consumers that include this header and use the masks/shifts in read-modify-write sequences or status decoding, typically with helpers/macros elsewhere in the AMD DRM driver.

The logical flow inside the file is register-table ordering rather than code flow:

1. The chunk begins in the tail of generic PLL bitfields, then covers VGA PPLL variants and UNIPHY transmitter/PLL state.
2. It transitions to display pipe gating/watermark controls.
3. The largest middle section maps Azalia/HDA controller, output codec, and input codec fields.
4. It then covers blender/writeback/converter and DC front-end controls.
5. The final section maps the chained display interrupt status registers, where high bit 31 of each continuation register points to the next continuation register.

The `DISP_INTERRUPT_STATUS*` groups are particularly flow-like from a status-walk perspective: `DISP_INTERRUPT_STATUS__DISP_INTERRUPT_STATUS_CONTINUE` leads to `DISP_INTERRUPT_STATUS_CONTINUE`, which can lead through continuation registers `2`, `3`, `4`, and `5`.

## State And Ownership

This chunk owns no mutable state. It defines compile-time numeric constants that describe hardware register layouts. State exists only in the underlying DCE 10.0 hardware registers and in driver code that reads, modifies, writes, or interprets those registers.

Important state categories represented by the macros:

- PLL/PPLL/UNIPHY state: clock source selection, divider/calibration status, lock detection, bias/analog trims, spread spectrum, PLL enable/reset, transmitter electrical settings, BIST/test/debug outputs, and TMDP/TPG controls.
- Power and display pipe state: stutter, DPM, NB p-state, watermark mask/control, urgency, arbitration, and repeater/debug fields.
- Audio state: HDA global capabilities/control/status, CORB/RIRB ring pointers, immediate command interfaces, stream descriptor controls, codec power/reset, pin presence and unsolicited responses, channel status/infoframe/multichannel settings, audio descriptor data, GTC embedding, CRC state, memory power gating, and enabled/disabled/format-change interrupt status.
- Blender/writeback/converter state: blending enable/mode, stereo/alpha controls, update locks/status, underflow interrupt, writeback configuration, converter format/source/window, CSC coefficients/clamps/rounding, test CRCs, and debug selection.
- Hotplug/front-end/interrupt state: HPD connect/RX interrupt status and controls, debounce/filter timing, scratch registers, VCE/display interaction control, and per-pipe display interrupt status bits.

Macro consumers must preserve register ownership and hardware sequencing rules defined outside this header. These macros do not encode reset values, access permissions, write-one-to-clear behavior, volatile ordering, or required delays.

## Dependencies

This chunk depends on the rest of the generated ASIC register header set for complete register access:

- The corresponding address/offset header, usually a sibling `*_d.h` or register-offset header, is needed to know which MMIO register a mask/shift applies to.
- Driver-side register access helpers are needed to perform reads/writes and field packing, such as AMDGPU/DC macros that combine a `MASK` and `SHIFT` with an MMIO address.
- Earlier and later portions of `dce_10_0_sh_mask.h` define adjacent register field groups and boundary-completing macros not visible in this requested range.
- Hardware documentation or the generator database is needed for semantic details not represented by macro names, including legal values, reset values, side effects, and read/write permissions.

Visible dependencies by subsystem include DCE display clocking/PHY code for PLL and UNIPHY fields, display pipe/power management code for DPG/DCFE fields, audio/HDA code for `AZALIA_*` fields, writeback/converter code for `WB_*` and `CNV_*` fields, hotplug/AUX handling for `DC_HPD_*` and `AUX*` interrupt fields, and display interrupt handling for `DISP_INTERRUPT_STATUS*` fields.

## Risks And Edge Cases

The chunk starts mid-register: earlier `PLL_CNTL` fields such as reset, power-down, bypass, post-div source, VCO/refclk selection, and anti-glitch fields are outside this range. A merged per-file report should avoid treating this chunk as the complete `PLL_CNTL` definition.

The chunk ends on `DISP_INTERRUPT_STATUS_CONTINUE5__CRTC6_TRIGA_INTERRUPT_MASK` at line 15166. Its matching `DISP_INTERRUPT_STATUS_CONTINUE5__CRTC6_TRIGA_INTERRUPT__SHIFT` macro is on the next line outside the requested range, so this chunk contains one visibly incomplete mask/shift pair at its trailing boundary.

Because this is a generated bitfield header, small numeric mistakes have high impact: an incorrect mask or shift can make driver code touch the wrong hardware bit, potentially breaking display clocks, PHY training, audio, hotplug, writeback, or interrupt handling. The header itself provides no type checking or range checking.

Several register families are repeated with numeric or lettered instance names, such as `VGA25/28/41`, `AUDIO_DESCRIPTOR0..13`, `SINK_DESCRIPTION0..17`, `AZALIA_CRC0/1`, `AZALIA_INPUT_CRC0/1`, `CRTC1..6`, `DIGB..DIGF`, `AUX2..6`, and `DC_HPD2..6`. Copy/paste or generator drift between instances would be easy to miss during manual review.

Some fields have shared or generic names across different registers, for example `ENABLE`, `POWER_CONTROL`, `FORMAT_CHANGED`, `CHANNEL_ID`, `LPIB`, `PRESENCE_DETECT`, and `PLL_UPDATE_PENDING`. Consumers must always qualify them with the full register macro name; using field-name-only assumptions would be unsafe.

The display interrupt status continuation chain is sensitive to bit 31 continuation flags. Missing a continuation status bit can cause later interrupt banks to be skipped; reading all continuation registers unconditionally may be safer in some handlers but must match the hardware's intended protocol.

This header does not state whether status bits are sticky, clear-on-read, write-one-to-clear, or level-sensitive. That behavior must be recovered from register documentation or caller code.

## Unresolved Cross-Chunk References

The complete `PLL_CNTL` field list begins before line 11657. Earlier fields and their semantics must be merged from the previous chunk.

The complete `DISP_INTERRUPT_STATUS_CONTINUE5` field list continues after line 15166. At minimum, the missing shift for `CRTC6_TRIGA_INTERRUPT` and later fields for CRTC6 trigger/vsync, DIGF, HPD6, AUX6, external timing sync, vertical interrupts, and continuation to `DISP_INTERRUPT_STATUS_CONTINUE6` are outside this range.

Address macros for all register groups are outside this chunk and likely outside this `*_sh_mask.h` file. Any report that maps fields to actual MMIO offsets must consult the matching DCE 10.0 register definition header.

Legal enumerated values for multi-bit fields such as PLL source selections, spread-spectrum controls, UNIPHY voltage/pre-emphasis settings, HDA format fields, converter format fields, CSC selection, and interrupt control modes are not defined in this chunk.

Driver call sites that use these macros are not in this file. The exact runtime sequencing, locking, register-update protocol, and interrupt-clearing behavior remain cross-file concerns for AMDGPU/DC display, audio, hotplug, and writeback code.
