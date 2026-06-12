# Chunk Research: chunk_f1190a6a6f0e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h`
Line range: 1-3623

## Scope and Role

This chunk starts the AMD DCE 6.0 shift/mask register-field header. It contains the copyright/license block, the `DCE_6_0_SH_MASK_H` include guard, and preprocessor constants for bit masks and bit shifts used to pack, unpack, set, clear, and test hardware register fields in Southern Islands-era AMD display code.

The visible range is declarative only: it defines `#define` constants and no C functions, structs, enums, storage, or executable statements. Its effective API is the macro namespace of `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` pairs. These are paired with register address macros from `dce_6_0_d.h` and used by driver code through direct MMIO accessors such as `RREG32`, `WREG32`, and read-modify-write helpers.

The chunk is not a complete view of the header. It ends at line 3623 inside the `DC_GPIO_GENLK_MASK` field group, so the rest of that register and many later DCE 6.0 register families continue in subsequent chunks.

## Visible Macro API

- Header guard: `DCE_6_0_SH_MASK_H` opens at lines 24-25. The closing `#endif` is outside this chunk.
- Every normal field is represented by a mask macro and a shift macro, for example `CRTC_CONTROL__CRTC_MASTER_EN_MASK` and `CRTC_CONTROL__CRTC_MASTER_EN__SHIFT`. Full-register fields use masks such as `0xffffffffL` and shift zero.
- Macro names encode the register and field, not a type-safe C object. Downstream code must combine them with the correct MMIO register address from companion address headers.
- Masks are mostly 32-bit constants with an `L` suffix. Shift values are hex literals, usually zero-padded in this DCE 6.0 header.
- A few field names contain the literal word `MASK`, yielding doubled spellings such as `DAC_CRC_SIG_CONTROL_MASK__DAC_CRC_SIG_CONTROL_MASK_MASK` and `DC_GPIO_DDC1_MASK__DC_GPIO_DDC1CLK_MASK_MASK`. These are generated names, not typos by themselves.

## Register Families Covered

- Lines 26-31 define ABM debug index/data fields for indirect debug register access.
- Lines 32-379 cover AFMT audio/video packet formatting: IEC 60958 channel-status fields, audio CRC/debug DTO controls, HDMI/DP audio infoframes, AVI infoframes, generic packet bytes/header, MPEG infoframes, ISRC payload bytes, audio test ramp controls, status bits, and VBI packet update controls.
- Lines 380-445 cover VGA attribute controller registers `ATTR00` through `ATTR14`, plus attribute data/index accessors `ATTRDR`, `ATTRDW`, and `ATTRX`.
- Lines 446-557 define repeated `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13` short audio descriptor layouts with channel count, supported frequencies, stereo-frequency bits, and descriptor byte fields.
- Lines 558-787 cover AUX channel control, arbitration, DPHY RX/TX timing/status, interrupt control, low-speed and software AUX data/status windows, and AUXP/AUXN impedance calibration.
- Lines 788-1678 define Azalia/HD-audio controller and codec fields: DMA control, DTO phase/module, codec converter format and digital converter fields, root/function parameters, pin controls, HBR/lipsync/sink info, unsolicited responses, channel allocation/multichannel enable fields, codec channel-status override registers, stream debug/index/data, FIFO sizing, latency counters, and audio-test debug access.
- Lines 1685-1758 cover backlight PWM and ABM-linked PWM state: duty-cycle levels, ambient/current/target/user levels, update sample rates, group lock/update-pending controls, PWM period, fractional mode, and output/power-sequence overrides.
- Lines 1759-1780 cover BPHYC DAC calibration and macro analog controls.
- Lines 1781-1834 cover pipe/audio connectivity and color conversion matrices `COMM_MATRIXA_*` and `COMM_MATRIXB_*`.
- Lines 1835-1948 cover legacy VGA CRT controller `CRTxx` register fields for horizontal/vertical timing, sync, cursor, start address, line compare, graphics latch, and protection/preset-row fields.
- Lines 1949-2456 cover CRTC timing-generator fields: per-pipe pixel-rate controls for CRTC0-5, 3D structure control, CRTC index/data, blanking colors, master enable, clock gating, double buffering, flow control, global swap lock, timing totals/blank/sync windows, interlace, interrupts, snapshots, stereo, test pattern, trigger A/B controls, update lock, vertical-total events, and vupdate/vsync status.
- Lines 2457-2506 cover cursor color, enable/mode, magnify, hotspot, position, size, surface address, request filter, and update-lock/pending/taken fields.
- Lines 2507-2566 cover VGA controls for D1 through D6, each with mode enable, timing select, sync polarity, overscan color enable, and rotation fields.
- Lines 2567-2724 cover DAC autodetect, comparator, clock enable, output control, CRC, data/index, FIFO status, powerdown, power control, source/stereo-sync selection, and sync tristate controls.
- Lines 2725-2946 cover `DC_ABM1_*` adaptive backlight and ambient/edge/color enhancement fields: ACE slopes/thresholds, ABM enable/source, HGLS locks, histogram result registers, sample rates, local-slope min/max/count/sum values, and overscan pixel values.
- Lines 2947-3084 cover DCCG clock/audio DTO fields: audio DTO modules/phases, DTO source selection, CAC status, clock gate disables, GTC enable/current/modulo, performance monitor selection/enables/run state, soft reset, test clock selection, debug index/data, and `DCCG_VPCLK_CNTL` light-sleep/memory-shutdown controls.
- Lines 3085-3126 cover DC debug output muxing, DMCU scratch, and DVO/VIP data mapping controls.
- Lines 3127-3222 cover DCFE soft reset fields for pipes 0-5, DCFE debug selection, and DCFE memory light-sleep/power-state controls.
- Lines 3223-3246 cover generic clock outputs `DC_GENERICA` and `DC_GENERICB`, including enable, select, and UNIPHY clock-source selection fields.
- Lines 3247-3623 cover the beginning of DC GPIO definitions: DDC1-DDC6 and DDCVGA A/EN/MASK/Y registers, GPIO debug controls, DVO data GPIO A/EN/MASK/Y registers, generic GPIO A/EN/MASK/Y registers, GENLK A/EN registers, and the first three `DC_GPIO_GENLK_MASK` macros.

## Control Flow

There is no local control flow in this chunk. The file is a compile-time constant table.

At runtime, control flow appears in consumers that include this header. Typical usage is:

1. Read a 32-bit register using a register address from `dce_6_0_d.h`.
2. Clear a field with `~<REGISTER>__<FIELD>_MASK`.
3. Insert a new value with `(value << <REGISTER>__<FIELD>__SHIFT) & <REGISTER>__<FIELD>_MASK`.
4. Write the updated value back, or test masked status bits directly.

Examples visible from local consumers include `dce_v6_0.c` testing and modifying `CRTC_CONTROL__CRTC_MASTER_EN_MASK` and audio code using `AFMT_AUDIO_PACKET_CONTROL__AFMT_60958_CS_UPDATE_MASK` and `AFMT_AUDIO_PACKET_CONTROL__AFMT_AUDIO_SAMPLE_SEND_MASK` in neighboring DCE versions. The chunk itself does not enforce ordering, locks, polling, or ack behavior; those behaviors live in driver code.

## State Modeled by the Macros

- AFMT/Azalia fields model display audio state: channel status, stream/channel IDs, packet send/update bits, FIFO overflow ack/status, audio infoframes, HBR capability/enable, lipsync, sink identity, supported rates, DMA snoop/isochronous mode, codec power/reset state, and unsolicited responses.
- AUX fields model DisplayPort AUX ownership/arbitration, software and low-speed transaction buffers, DPHY timing, timeout/error/status bits, interrupts, hot-plug disconnect state, and pad impedance calibration.
- VGA/CRT/CRTC fields model legacy and native timing state: totals, blanking windows, sync positions/polarity, interlace, frame and counter snapshots, CRTC master enable, update locks, interrupt masks/types/status, trigger state, stereo/3D state, and test pattern generation.
- Cursor fields model cursor memory address, size, position, hotspot, colors, display mode, magnification, urgent behavior, and update state.
- PWM/ABM fields model backlight levels, sample-rate counters, frame-start double-buffer locks, histogram/local-slope statistics, ACE coefficients, and ABM source/enable flags.
- DAC/BPHYC fields model analog output enable, calibration, comparator/autodetect, CRC, force-data, FIFO calibration, powerdown, output selection, and sync tristate state.
- DCCG/DCFE fields model display clock gating, DTOs, GTC counters, debug/perf muxes, soft resets, and light-sleep/memory-shutdown controls.
- GPIO fields model DDC/AUX/VGA/generic/DVO/GENLK pin values, output enables, masks, pull controls, receive status, strength, AUX pad mode, and polarity.

## Dependencies

- This header is consumed by AMD DRM display and SI-generation support code, including `amdgpu/dce_v6_0.c`, `amdgpu/si.c`, legacy power management, and DCE60 display/IRQ code.
- Register addresses are not defined here. Consumers must pair these masks with companion address macros from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_d.h`.
- Helper macros or functions outside this chunk perform the actual bitfield operations and MMIO reads/writes. This header supplies only numeric constants.
- Hardware semantics come from the DCE 6.0 register specification and from adjacent generated headers for later revisions (`dce_8_0_sh_mask.h`, `dce_10_0_sh_mask.h`, and others), which use the same naming scheme with revision-specific differences.
- Some fields represent side-effect hardware controls such as reset, ack, clear, update, force, lock, and powerdown bits. Correct semantics depend on callers knowing whether a bit is write-one-to-clear, sticky status, double-buffered, or a normal latched setting.

## Risks and Invariants

- The mask and shift macros must remain paired. A copied mask with a shift from a different field can silently program the wrong bits.
- This file is generated-style hardware data. Manual edits risk drifting from the register spec and from companion address headers.
- Because macros are untyped, the compiler cannot detect use of a DCE 6.0 mask with a register from another ASIC family or another register block that happens to share a similar field name.
- Several fields have duplicate or alias-like definitions over the same bits. For example, `AUX_ARB_CONTROL__AUX_DMCU_PENDING_USE_AUX_REG_REQ_MASK` and `AUX_ARB_CONTROL__AUX_DMCU_USE_AUX_REG_REQ_MASK` both map to bit 24, and the SW equivalents both map to bit 16. These may reflect read/write naming aliases, but consumer code must preserve the intended access direction.
- Some generated names are awkward but meaningful. Double `MASK_MASK` suffixes indicate a field named `*_MASK`, not necessarily a duplicate definition.
- Most values use `L`-suffixed integer constants. On normal Linux targets this is fine for 32-bit register values, but arithmetic should still be kept in unsigned 32-bit contexts when composing fields that touch bit 31.
- Hardware side-effect bits are easy to misuse. Fields named `*_ACK`, `*_CLEAR`, `*_RESET`, `*_FORCE_*`, `*_POWERDOWN`, `*_SOFT_RESET`, and `*_REG_LOCK` should not be treated as passive state without checking the caller-side protocol.
- The chunk includes repeated pipe/channel families (`CRTC0-5`, `D1VGA-D6VGA`, `DCFE0-5`, `DDC1-6`). The bit positions are intentionally similar, but the register addresses differ; loops must add the right block offset rather than infer addresses from macro names.
- Line 3623 stops in the middle of `DC_GPIO_GENLK_MASK`; any parser or report that assumes the visible range contains complete register groups will miss the remaining GENLK mask fields.

## Unresolved Cross-Chunk References

- The `DC_GPIO_GENLK_MASK` register group is incomplete at line 3623. The visible lines include only `DC_GPIO_GENLK_CLK_MASK` and `DC_GPIO_GENLK_CLK_PD_DIS_MASK`; the shift for `CLK_PD_DIS` and additional GENLK/VSYNC/SWAPLOCK mask, pull, and receive fields continue after this chunk.
- The include guard opened here is closed after the requested range.
- Later chunks of this same header define the remaining DCE 6.0 shift/mask macros, so consumers of the full header have a much larger API surface than is visible here.
- Register address definitions are external in `dce_6_0_d.h`; this chunk cannot identify absolute MMIO offsets by itself.
- Runtime semantics for ack/clear/update/lock/reset fields are unresolved in this chunk and must be read in the driver code that programs the corresponding registers.
