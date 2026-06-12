# Chunk Research: chunk_0ff50e927601_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`
Line range: 1-2681

## Scope

This chunk is the opening slice of the generated DCN 3.0.3 register-offset header. It contains the AMD MIT-style license, opens the `_dcn_3_0_3_OFFSET_HEADER` include guard, and defines preprocessor constants for display-core MMIO register offsets plus their `*_BASE_IDX` base-segment selectors.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. Address blocks visible in this slice cover VGA/MMHUBBUB, DCCG clocking, DMU/DMCU/DMCUB, interrupt routing, MCIF writeback/MMHUBBUB, HDA/Azalia audio, DCHUBBUB, VM request state, HUBP0, HUBP1, and the beginning of DPP0 color-management registers. The chunk ends inside the `dce_dc_dpp0_dispdec_cm_dispdec` address block at `mmCM0_CM_GAMCOR_LUT_CONTROL`.

## APIs And Data Defined

- The public API surface is a large set of macros named `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX`.
- `mm<REGISTER>` macros define register offsets, for example `mmDCCG_AUDIO_DTO0_PHASE 0x00ac`, `mmDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A 0x0509`, `mmHUBP0_DCSURF_PRI_VIEWPORT_START 0x05e9`, and `mmCM0_CM_GAMCOR_LUT_CONTROL 0x0d40`.
- `mm<REGISTER>_BASE_IDX` macros select the generated base-address segment used with the offset. This chunk uses base indexes `0`, `1`, and `2`; most display DCN blocks in the chunk use base index `2`, while early VGA/DCCG aliases include indexes `0` and `1`.
- The requested range contains 2,390 `#define` lines including the include guard. Excluding the guard, it contains 1,195 visible offset-style macros and 1,194 visible `BASE_IDX` macros. The mismatch is caused by line 2681 defining `mmCM0_CM_GAMCOR_LUT_CONTROL` while its `mmCM0_CM_GAMCOR_LUT_CONTROL_BASE_IDX` pair starts at line 2682 outside the requested range.
- Some macros intentionally share the same offset. Legacy VGA indexed/data aliases include examples such as `mmCRTC8_IDX`/`mmCRTC8_DATA`, `mmATTRDW`/`mmATTRX`/`mmATTRDR`, `mmGENMO_WT`/`mmGENS0`/`mmGENENB`, and similar read/write aliases.

Major visible register families include:

- VGA and legacy display aliases: `mmVGA_*`, `mmD1VGA_CONTROL` through `mmD6VGA_CONTROL`, CRTC/SEQ/GRPH indexed ports, DAC ports, and general VGA status/control aliases.
- DCCG clock generation and timing: PHY PLL pixel-clock resync controls, DP DTO phase/modulo registers, DISPCLK/DPPCLK/DSCCLK DTO controls, audio DTO controls, VSYNC latch/counter registers, clock-gating controls, soft reset, and SYMCLK enable/force-disable controls.
- DC performance monitors: repeated `mmDC_PERFMON0_*` through `mmDC_PERFMON6_*` counter, state, control, compare, and value registers appear across DCCG, DMU, MMHUBBUB, HDA, DCHUBBUB, and HUBP blocks.
- DMU, DMCU, and DMCUB firmware/control state: clock and memory power controls, firmware start/end/checksum registers, ERAM/IRAM access, interrupt masks and routing, master/slave communication registers, DMCUB memory-region windows, inbox/outbox queues, scratch registers, timers, fault addresses, and GPINT controls.
- Interrupt and timer routing: `mmDISP_INTERRUPT_STATUS*`, GPU timer start/read positions, `*_INTERRUPT_DEST` registers for DCCG/DMU/DCHUB/DPP/MPC/OPP/OPTC/OTG/DIG/I2C/HPD/AZ/AUX/DSC, and DMCU interrupt forwarding registers.
- MMHUBBUB and MCIF writeback: writeback buffer addresses, high addresses, sizes, resolutions, status registers, arbitration, p-state and self-refresh controls, warmup configuration, memory power, clock, reset, and outstanding counters.
- HDA/Azalia audio: stream index/data pairs for streams 0-15, output endpoint index/data pairs 0-7, input endpoint index/data pairs 0-7, controller DMA/CRC/capability/power registers, root codec parameter/control registers, and audio connectivity registers.
- DCHUBBUB and VM request state: SDPIF configuration, framebuffer/AGP/HBM aperture registers, return-path DCC/CRC controls, arbitration watermarks A-D, timeout/debug/performance controls, surface-check addresses, VM context 0-15 page table registers, default addresses, and VM fault status/address registers.
- HUBP instances 0 and 1: surface configuration, tiling, viewport, request-size, surface address and meta-address registers, flip controls, VM/TLB controls, TTU/QoS timing, prefetch/blank/flip/nominal parameters, cursor control and DMDATA registers, hubpret read-line controls, memory power state, and instance-local perf monitors.
- DPP0 front-end registers: DPP top control/CRC/host-read, CNVC format/color-key/pre-CSC controls, cursor color controls, DSCL scaler/filter/viewport/memory controls, and the first part of CM post-CSC, gamut-remap, bias, and gamma-correction LUT controls.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants that later C code uses to construct MMIO addresses or register tables.

The typical consuming flow is:

1. DCN 3.0.3 display code includes this offset header together with the matching shift/mask header.
2. Register-list macros paste a symbolic register name into `mm<name>` and `mm<name>_BASE_IDX`.
3. Address helpers combine the selected base segment with the offset, commonly through generated base arrays or `BASE(...)`-style macros.
4. The computed absolute register addresses are stored in per-block register tables or passed to MMIO read, write, and update helpers.

Bad data in this chunk therefore affects control flow indirectly. A wrong offset or base index can route a later register write to the wrong hardware register, changing behavior in display initialization, clock programming, firmware mailbox handling, interrupt routing, memory request scheduling, VM programming, plane fetch, cursor setup, writeback, audio, scaling, or color management.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its macros are compile-time data for hardware register addressing.
- Consumer-visible state includes display clocks and DTOs, VGA compatibility state, DMU/DMCU/DMCUB firmware control, DMCUB inbox/outbox queues, interrupt status/routing, MCIF writeback buffers, HDA/Azalia controller and codec state, DCHUBBUB watermarks and VM context programming, HUBP surface/cursor/request timing state, and DPP0 scaler/color-management state.
- `*_BASE_IDX` values are semantically part of each address. The same numeric offset can resolve to a different absolute MMIO location if paired with a different base segment.
- The generated naming scheme is part of the API. Token-pasting register-table macros depend on exact `mm` prefixes, instance numbers, block prefixes, and `_BASE_IDX` suffixes.

## Dependencies

- The matching field-definition header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`; it provides masks and shifts for fields inside many registers whose offsets are listed here.
- DCN 3.0.3 display-resource and block implementation files consume these macros when building register tables for DCCG, DCHUBBUB, HUBP, DPP, DMCUB, IRQ, audio, and related display blocks.
- Absolute register addressing depends on generated ASIC base-address data and helper macros in the AMD display stack. This header supplies only offsets and base-index selectors, not the base address arrays themselves.
- MMIO access depends on AMD display register helpers such as read/write/update functions and register-list macro layers that paste symbolic names into this header's macro names.
- Neighbor generated offset headers for other DCN revisions, such as `dcn_3_0_2_offset.h`, are structurally similar but are separate ASIC contracts; this chunk should not be mechanically substituted across ASIC versions without checking generated differences.

## Risks And Invariants

- The main invariant is exact generated register-map fidelity. Any numeric offset or base-index change can compile cleanly while silently targeting the wrong hardware address.
- Offset/base pairs must remain paired. This chunk ends with the offset macro `mmCM0_CM_GAMCOR_LUT_CONTROL` at line 2681; its `_BASE_IDX` pair is outside the range at line 2682.
- Duplicate offsets are not automatically errors. VGA aliases and indexed/data port names intentionally reuse offsets, and some control aliases such as repeated FMON names may also map to the same address.
- Repeated instance blocks must preserve their instance prefixes and strides. HUBP0 and HUBP1 are structurally similar but use different macro names and offsets; accidental cross-instance copying would compile but program the wrong display plane.
- Repeated performance monitor blocks have regular naming and layout. Consumers may rely on that regularity when constructing tables, but the prefix and base address still identify a specific hardware block.
- The include guard opens in this chunk and closes much later in the file, so this line range is not a standalone compilable header.
- Formatting oddities in generated headers should be treated carefully. Alignment whitespace is not semantically important, but macro names, values, and one-to-one pairing are.

## Unresolved Cross-Chunk References

- Line 2682 contains `mmCM0_CM_GAMCOR_LUT_CONTROL_BASE_IDX`, the missing pair for the final offset macro in this chunk.
- The rest of the DPP0 CM gamma-correction RAM controls and later DPP/display blocks continue after this range.
- The matching `dcn_3_0_3_sh_mask.h` field masks and shifts are outside this chunk, so field-level behavior cannot be verified from these offsets alone.
- Absolute MMIO addresses cannot be resolved without the generated base-address tables and helper macros used by the AMD display driver.
- Runtime code paths that program these registers are outside the chunk; this report only covers the offset macro definitions visible in lines 1-2681.
- The generator or source register database that produced this file is not visible here, so the authoritative reason for gaps, aliases, and base-index choices remains external.
