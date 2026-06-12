# Chunk Research: chunk_589b101df94e_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`  
Line range: 5110-7640

## Scope And Role

This chunk is a generated DCE 12.0 register-offset header slice for AMD display hardware. It contains only preprocessor constants: one `mm...` register offset macro for each hardware register and, normally, a matching `mm..._BASE_IDX` macro selecting the SOC15 base segment used to form the final MMIO address.

The range starts in the middle of the `dce_dc_dcp2_dispdec` address block, after the first DCP2 graphics surface setup registers. It then covers the rest of pipe 2's DCP block, the LB/DCFE/perfmon/DMIF/SCL/BLND/CRTC/FMT blocks for pipes 2, 3, and 4, and begins pipe 5's DCP block. The line range ends at `mmDCP5_DVMM_PTE_ARB_CONTROL` before its `_BASE_IDX` line and before the remaining DCP5 tail.

## APIs And Entry Points

- Register-offset macros for DCP2, DCP3, DCP4, and the visible portion of DCP5. These include graphics plane programming, surface addresses, compression, input/output CSC matrices, degamma/regamma/gamut remap, cursor registers, LUT programming, CRC registers, DVMM/PTE controls, stereo/rotation, and surface counter controls.
- Line-buffer macros for LB2, LB3, and LB4, covering data format, memory controls, viewport/window dimensions, vertical blank status, black keyer controls, alpha and overscan color, DLB data, and MVP LB control.
- DCFE macros for DCFE2, DCFE3, and DCFE4, covering clock, memory power, and flush control.
- DC perfmon macros for `DC_PERFMON5`, `DC_PERFMON6`, and `DC_PERFMON7`, each with counter control, state, monitor control, compare/current value, and high/low counter registers.
- DMIF page macros for `DMIF_PG2`, `DMIF_PG3`, and `DMIF_PG4`, including arbitration, chunk watermark, request limit, frame watermark, pipe urgent, DVMM, and status registers.
- Scaler macros for SCL2, SCL3, and SCL4, including coefficient RAM selection/tap data, mode, control, tap control, viewport and recout sizing/start registers, update, bypass, autocalculation, overscan, horizontal filter scale ratio, manual ratio, and mode-change mask.
- Blender macros for BLND2, BLND3, and BLND4, including control, vertical update lock, alpha/float control, underflow interrupt/status, and register-update status.
- CRTC timing macros for CRTC2, CRTC3, and CRTC4, including blanking, totals, sync, interlace, stereo, count/control, status, update locks, trigger/force counts, master update, test pattern, static screen, nominal V total, interrupt controls, CRC, manual flow control, startup/vertical interrupt timing, and DRR control.
- Formatter macros for FMT2, FMT3, and FMT4, including clamp, bit depth, control, dither seeds, CRC controls/signatures, stereo control, and 4:2:0 hblank early start.

## Control Flow

There is no executable control flow in this chunk. Its "flow" is compile-time macro expansion: driver code includes `dce_12_0_offset.h`, combines `mm..._BASE_IDX` with SOC15 base macros, and adds the raw `mm...` offset to form register addresses.

Visible consumers use helper macros such as `SR`, `SRI`, and `SRI(reg_name, block, id)` to build typed register tables. For example, DCE120 resource code computes per-CRTC offsets from `mmCRTCn_CRTC_CONTROL` constants, and DCE120 timing/IRQ code includes this offset header with `dce_12_0_sh_mask.h` to pair offsets with field shifts and masks.

## State And Invariants

- This slice contains 1212 non-`_BASE_IDX` register defines and 1211 `_BASE_IDX` defines. The missing base-index companion is explained by the chunk boundary: `mmDCP5_DVMM_PTE_ARB_CONTROL` is line 7640 and `mmDCP5_DVMM_PTE_ARB_CONTROL_BASE_IDX` appears immediately after this range.
- Every visible `_BASE_IDX` value in the requested range is `2`.
- Address blocks are grouped by display pipe instance. The visible pipe groups use regular address spacing: DCP2 starts around `0x095a`, DCP3 around `0x0b5a`, DCP4 around `0x0d5a`, and DCP5 around `0x0f5a`; similarly LB/SCL/CRTC/FMT blocks progress by pipe.
- The comments identify hardware address blocks and base addresses, but the actual usable addresses are derived by consumers from the base-index macro and offset macro rather than from comments.
- Macro names encode both block and instance. Consumers depend on exact token concatenation patterns such as `mm ## block ## id ## _ ## reg_name`.

## Dependencies

- This header depends on the surrounding generated header guard and file-level AMD license outside the requested lines.
- It is normally paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h` for field shifts and masks.
- SOC15 base-address headers such as `soc15_hw_ip.h` and ASIC offset headers such as `vega10_ip_offset.h` provide the `DCE_BASE__INST0_SEG...` values used with `_BASE_IDX`.
- Display driver consumers include DCE120 resource, timing-generator, IRQ, GPIO, and HW sequencer code. The visible usage pattern builds register tables and computes per-instance offsets; this chunk itself does not name those structs.
- Older DCE headers such as `dce_10_0_d.h`, `dce_11_0_d.h`, and `dce_11_2_d.h` expose similar logical register names at different addresses, so cross-generation code must include the correct header for the target ASIC.

## Risks And Edge Cases

- The line range is not aligned to address-block boundaries. It omits the opening DCP2 lines before `mmDCP2_GRPH_Y_START` and ends before the base index and tail registers for DCP5.
- A single wrong numeric offset or `_BASE_IDX` silently misdirects MMIO. Since these are compile-time constants, ordinary type checking will not detect hardware-map mismatches.
- The repeated pipe layout invites assumptions about fixed deltas between instances. Most visible blocks are regular, but consumers should still use named macros rather than arithmetic unless the local code explicitly validates the stride.
- The `_BASE_IDX` values are all `2` here, but consumers should not generalize this to the entire file or other ASIC generations.
- Comments contain address-block base addresses such as `0x1000`, `0x1800`, `0x2000`, and perfmon-specific bases, while macro values are offset-style addresses. Mixing comment base addresses with `mm...` values could double-count or address the wrong segment.
- Field-level semantics are not visible in this file. Correct bit programming depends on the matching shift/mask header and higher-level display code.
- The final visible macro lacks its companion `_BASE_IDX` inside this chunk, so any chunk-local parser that expects exact offset/base pairs will report one incomplete pair unless it looks across the boundary.

## Unresolved Cross-Chunk References

- The start of the DCP2 address block, including `mmDCP2_GRPH_ENABLE`, `mmDCP2_GRPH_CONTROL`, and primary/secondary surface address setup, is before line 5110.
- The `_BASE_IDX` for `mmDCP5_DVMM_PTE_ARB_CONTROL` and the remaining DCP5 registers, including flip-rate, GSL, rotation, underflow detection, and regamma LUT controls, continue after line 7640.
- Pipe 0, pipe 1, and the later pipe 5 companion blocks are outside this chunk, so full per-pipe comparison requires adjacent chunk reports.
- Register field shifts, masks, reset values, and bit meanings are in `dce_12_0_sh_mask.h` or hardware documentation, not in this offset slice.
- Runtime behavior is controlled by AMD display code that consumes these macros through register-table initializers and MMIO helper macros; this chunk only supplies the numeric constants.
- This is only a chunk report. It does not merge adjacent reports and does not mark any checklist item complete.
