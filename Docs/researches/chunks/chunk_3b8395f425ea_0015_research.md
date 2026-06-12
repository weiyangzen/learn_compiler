# Chunk Research: chunk_3b8395f425ea_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 35031-37441

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 shift/mask header. It contains preprocessor constants for register bit fields, not executable code. The visible range starts inside the `DIG2_HDMI_GENERIC_PACKET_CONTROL4` register definition and ends inside the `DP4_DP_ALPM_CNTL` register definition.

The range covers 2,170 `#define` lines: 1,086 `__SHIFT` constants and 1,084 `_MASK` constants. The major visible blocks are the tail of `DIG2` HDMI/TMDS definitions, all visible `DP3` DisplayPort definitions, all visible `DIG3` frontend/backend HDMI/TMDS definitions, and the beginning-to-middle of the `DP4` DisplayPort block through the first three `DP4_DP_ALPM_CNTL` masks.

## APIs And Data Defined

- The public API surface is macro-only. Macros are named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Each `__SHIFT` macro gives the field's bit position in its 32-bit MMIO register. Each `_MASK` macro gives the corresponding field mask, with values written as long integer literals such as `0x00000001L` or `0xFFFF0000L`.
- `DIG2` definitions in this range include HDMI generic packet line fields, HDMI double-buffer status/control, ACR CTS/N fields for 32/44/48 kHz audio clocks, AFMT audio clock controls, DIG backend enable/source/mode/HPD fields, TMDS control characters, sync patterns, DC balancer controls, CTL generator controls, version, and force-disable fields.
- `DP3` definitions cover DisplayPort link status, pixel format, MSA colorimetry/misc/timing, video timing and stream controls, DPHY training/symbol/scrambler/CRC/fast-training controls, secondary data packet controls, audio M/N values, MST/MSE allocation and status fields, MSO/DSC controls, generic secondary packet slots `GSP0` through `GSP11`, metadata transmission, bytes-per-pixel, ALPM controls, and `GSP8` through `GSP11` dedicated controls/status.
- `DIG3` definitions cover digital frontend selection, output CRC, generated clock/test/random patterns, FIFO status/error counters, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet/GC/DB/ACR status fields, AFMT audio clocking, backend controls, TMDS sync/control/DC-balancer fields, version, and force-disable.
- `DP4` definitions mirror the `DP3` DisplayPort field families through `DP4_DP_ALPM_CNTL`, but this chunk stops before the full `DP4_DP_ALPM_CNTL` mask set and before `DP4` `GSP8`-plus dedicated controls.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by AMD display driver code at compile time through register access helpers and register-list initializers.

The typical consuming flow is:

1. A DCN 3.1.5 implementation includes `dcn_3_1_5_offset.h` for register offsets and this `dcn_3_1_5_sh_mask.h` header for field positions and masks.
2. Register table macros or direct register helpers paste a symbolic register and field name into the `__SHIFT` and `_MASK` macro names.
3. Update helpers use the mask to clear or isolate a field and the shift to position the new value before MMIO write, or to extract field values after MMIO read.
4. The resulting writes affect HDMI/TMDS/DIG/DP link programming, packet scheduling, audio clock regeneration, MST/MSO/DSC state, ALPM state, and double-buffer handshakes.

## State And Data Effects

- This header has no mutable C state and performs no reads or writes by itself.
- The constants describe hardware register layout. State changes happen only in consumers that use these masks and shifts in MMIO reads, writes, or read-modify-write updates.
- Visible state domains include HDMI generic/infoframe/audio packets, HDMI and DP double-buffer pending/taken/lock bits, audio clock regeneration values, DIG frontend/backend routing, TMDS encoder controls, DP link-training status, DP video stream timing, DPHY training/scrambling/CRC state, DP secondary packet scheduling, MST/MSE allocation slots, MSO stream splitting, DSC enable and bytes-per-pixel, metadata packet scheduling, and ALPM sleep/standby requests.
- Several fields represent status or handshake state rather than ordinary configuration, for example `*_PENDING`, `*_TAKEN`, `*_SEND_ACTIVE`, `*_SEND_DEADLINE_MISSED`, CRC result fields, FIFO overflow/underflow flags, and link-training/status fields.

## Dependencies

- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`; consumers need both offsets and shift/mask constants to access fields correctly.
- Direct in-tree includes of the DCN 3.1.5 generated register headers appear in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`.
- Field macros depend on naming conventions used throughout AMD display code, including token-pasting register macros that expect exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` forms.
- The hardware semantics are external to the header: the ASIC register database/generator, DCN display code, DMUB code, IRQ/GPIO/resource initialization, and MMIO helper macros define when and how these fields are used.
- The visible `DIG2`, `DP3`, `DIG3`, and `DP4` instance numbers must align with the corresponding offset-header register instances and hardware DIO/DIG/DP address blocks.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A one-bit shift or mask error can silently write the wrong hardware field while still compiling cleanly.
- Shift/mask pairs must stay synchronized. A consumer usually expects both macros for a field; this chunk's two missing pairs are caused by chunk boundaries, not necessarily by source defects.
- The range is not syntactically or semantically standalone. It begins after the `DIG2_HDMI_GENERIC_PACKET_CONTROL4__HDMI_GENERIC6_LINE__SHIFT` and `DIG2_HDMI_GENERIC_PACKET_CONTROL4__HDMI_GENERIC7_LINE__SHIFT` definitions, and it ends before the remaining `DP4_DP_ALPM_CNTL` masks.
- Repeated DP3/DP4 and DIG2/DIG3 blocks are intentionally similar but instance-specific. Copying fields between instances without preserving prefixes can redirect writes to the wrong display engine.
- Many control groups include write-one-clear, pending/taken, send-active, or deadline-missed fields. Consumers must know which bits are writable commands versus read-only status before using the masks in generic read-modify-write paths.
- Wide line-number fields commonly occupy `0xFFFF0000L`, while single-bit enable/status fields occupy sparse low bits. Validation tools should check mask/shift consistency but should not assume fields are densely packed.
- This generated header should not be hand-edited casually; regeneration or hardware database comparison is the safer validation path.

## Unresolved Cross-Chunk References

- Lines before 35031 contain the start of `DIG2_HDMI_GENERIC_PACKET_CONTROL4`, including the missing shift macros for the two line fields whose masks are visible at the top of this chunk.
- Lines after 37441 contain the rest of `DP4_DP_ALPM_CNTL`, including masks for standby pending, immediate sleep/standby, training-switch-between-video, and sleep/standby line number, followed by later `DP4` packet-control definitions.
- The offset values for every register named here are outside this chunk in `dcn_3_1_5_offset.h`.
- The earlier `DIG2` frontend/HDMI packet-control definitions and later `DP4` `GSP8`-plus definitions are outside this requested range, so this chunk cannot establish complete per-instance coverage.
- The actual MMIO read/write paths, field update helpers, and runtime sequencing rules for HDMI, TMDS, DP, MST, DSC, MSO, metadata, and ALPM programming are outside the header.
