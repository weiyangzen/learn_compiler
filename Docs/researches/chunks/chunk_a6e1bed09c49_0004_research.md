# Chunk Research: chunk_a6e1bed09c49_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`  
Line range: 11519-15030

## Scope

This chunk is a declarative register bitfield section from the AMD DCE 11.2 generated ASIC register mask header. It contains only C preprocessor `#define` constants, almost entirely paired `*_MASK` and `*__SHIFT` macros. There are no functions, structs, enums, inline helpers, executable statements, or local comments in this line range.

The visible register families cover the tail of color-management output conversion, denormalization clamp and gamma correction registers, UNP graphics/front-end registers, legacy VGA register fields, DPG/DPGV display power-gating and watermark controls, and a large Azalia/HD-audio over HDMI/DP register block. The chunk starts mid-family with `PRESCALE_VALUES_B__PRESCALE_SCALE_B` and ends mid-family at `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL7_ENABLE__MULTICHANNEL7_CHANNEL_ID_MASK`; its final `__SHIFT` partner is outside this requested range.

## APIs And Data Surface

The exported surface is macro-only. Downstream AMDGPU/DC/DCE code can use these constants to compose register values, extract bitfields from MMIO reads, or describe hardware register layouts to generic register access helpers.

Major visible macro groups:

- Color management and CSC: `COL_MAN_OUTPUT_CSC_CONTROL`, paired `OUTPUT_CSC_C11_C12_*` through `OUTPUT_CSC_C33_C34_*`, `DENORM_CLAMP_CONTROL`, per-channel `DENORM_CLAMP_RANGE_*`, `COL_MAN_FP_CONVERTED_FIELD`, `GAMMA_CORR_CONTROL`, `GAMMA_CORR_LUT_*`, and `GAMMA_CORR_CNTLA/CNTLB_*` start/slope/end/region controls.
- UNP graphics path: `UNP_GRPH_CONTROL`, `UNP_GRPH_CONTROL_C`, `UNP_GRPH_CONTROL_EXP`, swap controls, primary/secondary L/C surface addresses and high-address registers, pitch, viewport offsets and extents, update/lock bits, outstanding request limits, DVMM PTE/debug state, page-flip interrupt status/control, stereo-sync flip state, CRC controls, hardware rotation, and UNP debug/test indexed access.
- Legacy VGA and DAC state: `GENMO_*`, `GENENB`, `GENFC_*`, `GENS*`, `DAC_*`, VGA sequencer `SEQ*`, CRTC `CRT*`, graphics controller `GRA*`, attribute controller `ATTR*`, render/source/mode controls, memory base/pitch/surface-address controls, HDP/cache controls, per-display `D1VGA_CONTROL` through `D6VGA_CONTROL`, VGA interrupts/status/test/debug controls, and sequencer reset controls.
- BPHY/DAC and DPG/DPGV display power controls: `BPHYC_DAC_*`, `DPG_PIPE_*`, `DPG_WATERMARK_MASK_CONTROL`, `DPG_PIPE_STUTTER_CONTROL`, `DPG_PIPE_NB_PSTATE_CHANGE_CONTROL`, non-latched stutter controls, DPG repeaters/debug/DVMM status, and mirrored `DPGV0_*`/`DPGV1_*` variants.
- Azalia root/controller registers: immediate command interfaces, global capabilities/version/control/status, wake/status, stream payload capability, interrupt control/status, CORB/RIRB buffers, DMA position, stream synchronization, latency counters, DMA/cache/clock controls, CRC controls, FIFO/output/pack error state, DTO/SCLK/underflow controls, and payload/arbitration controls.
- Azalia codec function/converter/pin surfaces for F0 and F2: root/function parameters, power/reset/subsystem IDs, audio widget capabilities, stream format and sample-rate fields, converter format/channel-stream IDs, digital converter channel-status fields, stripe/ramp/GTC embedding controls, pin capabilities and configuration defaults, speaker/channel allocation, audio descriptors, multichannel enable/mute/channel-id fields, lipsync/HBR controls, sink info/description fields, hot-plug, unsolicited response, LPIB snapshot, IEC 60958 channel status override bytes, input converter fields, and input pin fields.

## Control Flow

There is no runtime control flow in this chunk. The ordering is data-layout ordering: register groups are emitted as contiguous macro blocks, and each logical bitfield is represented by a mask macro plus a shift macro. The effective downstream flow is established by users of the header:

- Write paths normally clear a target mask from a register value, left-shift a field value by the corresponding `__SHIFT`, mask it, and OR it into the register value before MMIO write.
- Read paths normally mask a register value and right-shift by the corresponding `__SHIFT` to recover a field value.
- Indexed register access is implied for groups such as `COL_MAN_FP_CONVERTED_FIELD`, VGA `SEQ8/CRTC8/GRPH8`, `UNP_TEST_DEBUG_*`, `DPG_TEST_DEBUG_*`, and Azalia immediate command/index/data interfaces, but the actual index sequencing is not visible in this header slice.
- Repeated hardware instances are encoded by macro name rather than loops: display VGA controls are duplicated as `D1VGA_CONTROL` through `D6VGA_CONTROL`; display power-gating variants appear as base `DPG_*` plus `DPGV0_*` and `DPGV1_*`; audio descriptors and sink descriptions are expanded as numbered macros.

## State

This file does not allocate or mutate software state. The state described by the macros is hardware register state in DCE 11.2 display/audio blocks.

Visible state categories include:

- Color output state: output color-space conversion matrix coefficients, denormalization clamp mode/ranges, input/output gamma LUT controls, and gamma piecewise region descriptors for A/B channels.
- Graphics plane state: UNP graphics format, tiling, crossbar/endian swap, primary/secondary surface addresses, pitch, viewport coordinates, update locks, pending/taken update flags, DVMM PTE behavior, page-flip interrupts, stereo-sync flip pending bits, CRC capture, rotation, and debug selectors.
- VGA compatibility state: generic VGA mode/status, DAC palette indexing/data, sequencer reset/memory-map controls, CRTC timing/cursor/display-start fields, graphics controller modes, attribute palette/mode fields, display-pipe VGA selection, render mode, cache/memory aperture behavior, interrupts, and clear/status bits.
- Power and watermark state: DPG/DPGV arbitration weights, urgency/stutter/NB-pstate watermarks, DPM and memory-clock change enables, non-latched stutter policy, repeater programming, and DVMM forced-flip status/clear bits.
- Azalia audio state: HDA global controller capabilities and reset/interrupts, CORB/RIRB and DMA descriptors, stream format/control/status, cyclic buffer and LPIB positions, clock gating, CRC/debug counters, output/input payload capabilities, codec power/reset/subsystem identity, HDMI/DP pin capabilities/config defaults, audio descriptors, sink information, channel allocation, IEC 60958 channel-status overrides, converter digital status, GTC timestamp embedding, hot-plug and unsolicited response state, HBR enable/capability, and multichannel enable/mute/channel-id fields.

## Dependencies

This chunk depends on the rest of `dce_11_2_sh_mask.h` for a complete DCE 11.2 bitfield namespace. The adjacent chunks provide preceding color-management and register families and the remaining Azalia definitions after line 15030.

The macro names correspond to register names defined elsewhere, typically in the companion offset/address header for this ASIC generation. Consumers need both the register address macro and the mask/shift macro to perform typed MMIO access.

Likely users are AMDGPU display and audio code under `drivers/gpu/drm/amd/`, especially DCE/DC register access layers that include generated `asic_reg` headers and use register helper macros for read-modify-write operations. This chunk itself has no include dependencies visible because it is only a section of a larger header.

Several fields mirror hardware specifications rather than Linux-owned abstractions:

- VGA fields depend on legacy VGA register semantics and DCE-specific display-pipe routing.
- Azalia fields depend on HD Audio/HDMI/DisplayPort audio codec semantics, including CORB/RIRB, stream descriptors, pin widget capabilities, IEC 60958 channel-status bytes, sink descriptors, and unsolicited response behavior.
- DPG/DPGV fields depend on display memory arbitration, stutter/self-refresh, NB p-state change, DVMM, and watermark programming rules enforced in other driver code.

## Risks

- Mask/shift correctness is critical. A one-bit error can silently program the wrong hardware field, corrupt adjacent fields, or misread status bits. This is especially risky for dense registers such as Azalia interrupt/status fields, VGA timing fields, DPG watermarks, and gamma region descriptors.
- Some register names contain repeated `MASK` wording, such as `*_WATERMARK_MASK_MASK` and `GAMMA_CORR_LUT_WRITE_EN_MASK__..._MASK`. These are legitimate generated names for fields named `*_MASK`, but they are easy to misuse or "simplify" incorrectly.
- The chunk contains many repeated numbered and instance-specific patterns. Mechanical edits can accidentally change one instance but not its peers, for example `D1VGA_CONTROL` through `D6VGA_CONTROL`, `DPGV0` versus `DPGV1`, audio descriptor 0-13, or multichannel lane groups.
- The line range ends after a `_MASK` without the matching `__SHIFT` for `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL7_ENABLE__MULTICHANNEL7_CHANNEL_ID`; tools that process chunks independently must not infer that the field has no shift definition.
- Read/clear/status fields are indistinguishable from writable control fields at this layer. Downstream code must know register access semantics from the register spec or driver logic; this header only provides bit positions.
- Several fields represent global or timing-sensitive hardware behavior: controller reset, stream DMA control, CORB/RIRB pointers, clock gating, hot-plug/unsolicited response, display stutter/DPM/P-state watermarks, and page-flip update locks. Incorrect values can cause display underruns, audio loss, missed hot-plug events, or hangs.

## Unresolved Cross-Chunk References

- Lines before 11519 contain the beginning of the color-management family, including at least the earlier pieces of `PRESCALE_VALUES_B` and likely related input gamma/prescale fields needed to understand the first visible macro.
- Lines after 15030 contain the rest of `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL7_ENABLE`, starting with the missing `MULTICHANNEL7_CHANNEL_ID__SHIFT`, and likely additional F2 input-pin or Azalia tail definitions.
- Companion address/register headers are not visible in this chunk, so exact MMIO offsets and register instance mapping cannot be resolved here.
- Consumer code that writes these fields is outside this header. This report cannot determine which masks are actively used, which are legacy/generated-only, or which register fields have special read-clear/write-one-to-clear semantics.
- Hardware-level semantics for enumerated values are not included. The macros identify bit positions but not valid value ranges beyond mask widths, reset values, side effects, or programming sequences.
