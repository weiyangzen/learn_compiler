# Chunk Research: chunk_a535ece4dfd4_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 13000-15259

## Scope

This chunk is the final slice of the generated DCN 3.5.1 register-offset header. It starts in the middle of an MPC register pair with `regMPC_HOST_READ_CONTROL_BASE_IDX`, then continues through the tail of the MPC block, output color-space conversion offsets, HPO/HDMI encoder blocks, ABM instances, MPCC MCM color-management instances, DLPC, DPIA, HDA/Azalia audio, DIO DPIA muxes, DIG stream mapper registers, and the closing `#endif`.

The content is data-only C preprocessor API. It defines register offset constants and paired `*_BASE_IDX` constants. There are no functions, structs, enums, inline helpers, loops, or executable statements in this range.

## APIs And Data Defined

- The public API surface is a set of `#define` symbols named `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX`.
- `reg<REGISTER>` symbols hold generated register offsets, for example `regMPC_OUT0_MUX 0x03d8`, `regAFMT5_AFMT_ACP 0x091b`, `regMPCC_MCM0_MPCC_MCM_SHAPER_CONTROL 0x0453`, `regDPIA_MU_CLOCK_CTRL 0x13800`, and `regDIG4_STREAM_MAPPER_CONTROL 0x1f11`.
- `reg<REGISTER>_BASE_IDX` symbols hold the base-segment selector consumed by AMD display register-access macros. Visible base index values are `0`, `1`, `2`, and `3`; most display/HPO/MPC/ABM/MPCC/DPIA registers use `3`, DIO/DLPC/DIG use `2`, most HDA/Azalia controller endpoint aliases use `0`, and the wall-clock alias uses `1`.
- The requested range contains 1,067 visible register-offset macros and 1,068 visible base-index macros. The extra base-index macro is because line 13000 is the `regMPC_HOST_READ_CONTROL_BASE_IDX` partner for a register offset defined in the previous chunk.

Major visible register families include:

- MPC pending/update-lock and DWB selection: DPP pending status, pending misc status, four sets of `ADR/CFG/CUR` vupdate lock registers, and `regMPC_DWB0_MUX`.
- MPC output mux, denormalization, clamp, and output CSC: `regMPC_OUT0_*` through `regMPC_OUT3_*`, a common CSC coefficient-format register, and per-output CSC mode plus A/B coefficient rows.
- DC performance monitors for MPC and HPO: `regDC_PERFMON15_*` and `regDC_PERFMON23_*` with counter control, state, value, high, and low registers.
- HPO/HDMI stream encoder subblocks: AFMT5 audio/infoframe registers, VPG5 generic packet and ISRC/MPEG registers, DME5 control and memory control, HPO top clock/hardware control, DP stream mapper control registers, HDMI link encoder control/clock control, HDMI FRL config/status/memory control, HDMI stream encoder clock/input/fifo controls, and HDMI TB encoder packet/ACR/audio/video-related registers.
- ABM instances 0-3: each instance exposes PWM user/ambient/target/current/final/min duty-cycle controls, update/sample/lock controls, ABM1 control and coefficient selection, ACE offsets/thresholds, histogram and luma-statistics controls, histogram bin controls, 24 histogram result registers, and a backlight master lock.
- MPCC MCM instances 0-3: each instance contains shaper controls, RGB offsets/scales, shaper LUT index/data/write mask, RAMA/RAMB start/end/region controls, 3D LUT mode/index/data/control/output normalization/output offsets, 1D LUT controls, 1D LUT RAMA/RAMB start/slope/base/end/offset/region controls, and memory power control.
- DLPC and DPIA: DLPC enable/count/snapshot/power/resync/spare/counter-init registers, plus DPIA MU clock/reset controls for ports 0-3, TPI status, interrupts, RBBMIF timeout/status, microsecond reference, port adapter status, glue control, and performance counter controls/index/data.
- HDA/Azalia and DIO tail blocks: AZ controller CORB/RIRB/immediate command/DMA/wall-clock aliases, endpoint immediate command data/index aliases, four DPIA mux controls, and five DIG stream mapper controls.

## Control Flow

There is no runtime control flow in this chunk. Its control effect is indirect: driver code includes this generated header and token-pastes or table-initializes these names to calculate MMIO addresses.

The expected consuming pattern is:

1. DCN 3.5.1 display code includes `dcn_3_5_1_offset.h` with the matching shift/mask header.
2. Register-list macros reference symbols such as `regMPC_OUT0_CSC_MODE` and `regMPC_OUT0_CSC_MODE_BASE_IDX`.
3. Register-access helpers combine the offset and base index with SoC base-address tables.
4. The resulting addresses are used by MMIO read, write, and update helpers for display programming.

Because this is the tail of the file, it also closes the include guard. Any chunk-local extraction that omits earlier lines is not a complete standalone header.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants define compile-time data used to access display hardware state.
- Consumers can use these constants to program or inspect MPC output routing and color conversion, HPO/HDMI packet/audio/FRL/TB state, ABM backlight and histogram state, MPCC color-management LUT state, DLPC power/count state, DPIA MU state, HDA/Azalia command/ring state, DIO mux selection, and DIG stream mapping.
- `*_BASE_IDX` values are semantically part of the address. A correct numeric offset paired with the wrong base index can still target the wrong register aperture.
- Some symbols intentionally alias the same offset in the HDA/Azalia blocks, where different logical views of a register share addresses such as `0x0000`, `0x0001`, `0x0004`, `0x0005`, and `0x0006`.

## Dependencies

- This file is a generated ASIC register-map header for DCN 3.5.1 under the AMD DRM display stack.
- Field-level interpretation depends on the matching `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h` header. This chunk only gives offsets and base-index selectors, not bit masks or shifts.
- Runtime use depends on AMD display register-access infrastructure that maps base index values to absolute MMIO bases and combines them with `reg*` offsets.
- Consumers are typically DCN/HPO/MPC/MPCC/ABM/DIO/DPIA/HDA display modules that build register tables from these generated names. The exact call sites are outside this chunk.
- The address-block comments encode the generator's hardware block grouping and base-address metadata, but the generator/source register database is not present here.

## Risks And Invariants

- Exact generated values are the primary invariant. Any manual change to an offset or base index can silently redirect MMIO to an unrelated hardware register.
- Offset and base-index macros must remain paired by exact name. Line 13000 is a cross-chunk pair half for `regMPC_HOST_READ_CONTROL`; local pair checkers must account for that.
- Token-pasting consumers require exact spelling, instance numbering, and suffix order. Renaming `regABM3_*`, `regMPCC_MCM2_*`, or `regHDMI_TB_ENC_*` symbols would break builds even if numeric values were unchanged.
- Repeated instance blocks are highly regular but not interchangeable. ABM0-ABM3, MPCC_MCM0-MPCC_MCM3, and DPIA/DIG/DIO mux instance registers must preserve their instance-specific prefixes and offsets.
- Shared HDA/Azalia offsets are intentional register aliases, not necessarily duplicate-generation errors.
- The visible MPCC MCM blocks are large indexed LUT programming surfaces. A wrong LUT index/data/control offset can corrupt color-management programming rather than failing obviously at compile time.
- The final `#endif` is part of the header's syntactic integrity. Regenerating or slicing the file must preserve the include guard opened in an earlier chunk.

## Unresolved Cross-Chunk References

- `regMPC_HOST_READ_CONTROL` itself is defined before line 13000; this chunk only contains its `_BASE_IDX` partner.
- The include guard opening, license text, and earlier register families are outside this range.
- The matching shift/mask definitions for all registers listed here are outside this file range and must be read from `dcn_3_5_1_sh_mask.h`.
- Absolute MMIO addresses cannot be resolved from this chunk alone because the base-address tables and register-access macros are external.
- The driver functions that program ABM, MPCC MCM, HPO/HDMI, DPIA, DIO, DIG, DLPC, and HDA registers are outside this chunk, so access ordering, locking, and runtime sequencing cannot be validated here.
