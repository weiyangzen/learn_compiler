# Chunk Research: chunk_02a0319ad4c6_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 12979-15574

## Scope

This chunk is a generated AMD DCN 3.0.2 register-offset header slice. It contains preprocessor constants for memory-mapped and indirect register addresses, plus `_BASE_IDX` selector constants for many MMIO registers. It is not executable C.

The range starts in the middle of the `MPCC_OGAM1` register table: line 12979 is only the `_BASE_IDX` partner for `MPCC_OGAM_RAMA_REGION_16_17`, whose address macro is immediately before the chunk. It ends in the middle of `azf0endpoint1_endpointind`, after `ixAZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4`; the rest of endpoint 1 continues after the chunk.

## APIs And Data Defined

- Defines 2,399 macros total: 1,413 address/index macros and 986 `_BASE_IDX` macros.
- Continues partial `mmMPCC_OGAM1_*` output-gamma definitions for RAMA region entries, complete RAMB start/slope/base/end/offset/region entries, gamut remap mode/format, and A/B gamut remap coefficient registers.
- Defines complete `dce_dc_mpc_mpcc_ogam2_dispdec`, `ogam3`, and `ogam4` blocks. Each has 176 macros covering OGAM control, LUT index/data/control, RAMA and RAMB piecewise region programming, gamut remap mode/format, and matrix coefficient registers. Their base-address comments are `0x400`, `0x600`, and `0x800`; the emitted register offsets use the `0x0200`, `0x0300`, and `0x0400` ranges with base index `3`.
- Defines `dce_dc_mpc_mpc_cfg_dispdec` offsets for MPC clock control, soft reset, CRC control/results, perfmon event control, bypass background color, host read control, DPP/pending status, five VUPDATE lock-set groups for address/config/cursor state, and `MPC_DWB0_MUX`.
- Defines `dce_dc_mpc_mpc_ocsc_dispdec` offsets for output mux and denormalization controls on outputs 0-4, output CSC coefficient format, CSC mode, and A/B CSC coefficient matrix registers for outputs 0-4.
- Defines `dce_dc_mpc_mpc_rmu_dispdec` offsets for RMU control and memory power, repeated RMU0/RMU1/RMU2 shaper LUT programming, RAMA/RAMB shaper region tables, 3D LUT mode/index/data/read-write control, output normalization, and RGB output offsets.
- Defines `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec` offsets for `DC_PERFMON25` counter control/state/current-value/hi/low registers, then a small `DME5` control and memory-control pair under a new base-address comment.
- Includes an empty visible address block marker for `dce_dc_hpo_hdmi_stream_enc0_hdcp2_hdcp2_dispdec`, followed by `dce_dc_hpo_hpo_top_dispdec` with `HPO_TOP_CLOCK_CONTROL` and another base-address comment with no visible defines in this slice.
- Defines five complete OPP ABM blocks, `ABM0` through `ABM4`, each with 120 macros for PWM ambient/user/target/current/final/minimum levels, ABM control, update sample rate, lock, ACE slope/threshold/misc controls, histogram/luma statistics, sample rates, histogram-bin shift registers, 24 histogram result registers, and backlight master lock.
- Defines HDA/Azalia controller MMIO offsets for CORB/RIRB pointers, control/status/size registers, immediate command/response interfaces, DMA position buffer addresses, and wall-clock alias. Several logical registers intentionally share the same address offset and differ by field interpretation in companion mask headers.
- Defines Azalia endpoint and input-endpoint immediate command aliases, legacy VGA sequencer/CRT/graphics/attribute indirect indexes, F2 codec endpoint indexes, audio descriptor indexes, sink-info indexes, input/output CRC result indexes, F2 input endpoint codec indexes, root codec indexes, stream0-stream15 latency/FIFO counter indexes, full endpoint0 F0 codec indexes, and the first part of endpoint1 F0 codec indexes.

## Control Flow

There is no local control flow. Runtime behavior comes from other AMDGPU DC code expanding these constants in register access macros.

The implicit programming flow is:

- ASIC-specific DCN 3.0.2 tables include this header to resolve register addresses for hardware blocks.
- Register helpers combine an address macro with its `_BASE_IDX` to select the correct register aperture, or use `ix*` values as indirect indexes through an indexed register interface.
- Display color-management paths program MPCC OGAM LUTs, RAMA/RAMB piecewise regions, gamut remap matrices, MPC output CSC, RMU shaper LUTs, and RMU 3D LUTs.
- Display output and diagnostics paths use MPC clock/reset/CRC/perfmon/pending/VUPDATE/DWB/HPO registers.
- Backlight and adaptive brightness paths use ABM PWM, ACE, luma-statistics, histogram, and lock registers.
- Audio paths use HDA/Azalia CORB/RIRB, immediate command, endpoint, descriptor, sink-info, CRC, stream, and codec-node indexes.

## State And Data Effects

- This chunk declares no storage and directly mutates no C state.
- The macros indirectly control hardware MMIO or indexed-register state when consumed by register reads/writes elsewhere.
- `_BASE_IDX` is part of the register address contract. Most display MMIO registers in this chunk use base index `3`, HDA controller/endpoint MMIO mostly uses base index `0`, and `WALL_CLOCK_COUNTER_ALIAS` uses base index `1`.
- Many repeated blocks are instance-sensitive: OGAM1-4, MPC output 0-4, RMU0-2, ABM0-4, stream0-15, and endpoint0/endpoint1 use similar names but distinct hardware instances or indirect windows.
- Several aliases intentionally share the same numeric address, especially HDA CORB/RIRB/immediate command registers. Correct consumers need companion field masks and the access path, not just the numeric offset.

## Dependencies

- Depends on companion generated DCN 3.0.2 mask/shift headers for field layout and legal bit packing.
- Depends on AMDGPU DC register access helpers that understand `mm*` direct MMIO offsets, `ix*` indirect indexes, and `_BASE_IDX` base-selection values.
- Depends on generated register-list structs and block translation tables in the AMD display driver that map these macros into per-ASIC register tables.
- Depends on hardware documentation or generated databases for access semantics: read-only status, write-one-clear, indexed access windows, LUT write protocols, and valid enum values are not encoded here.
- Depends on adjacent chunks for complete `MPCC_OGAM1` and `azf0endpoint1_endpointind` coverage.

## Risks And Invariants

- This is hardware ABI data. A one-character macro-name or numeric-offset error can compile cleanly while programming the wrong register.
- Every direct `mm*` address macro that has a `_BASE_IDX` partner must keep the pair synchronized. Dropping or changing a `_BASE_IDX` changes the target aperture even when the offset value remains unchanged.
- Repeated generated instances must remain structurally aligned unless the hardware database intentionally diverges them. OGAM2-4 and ABM0-4 are especially repetitive in this slice.
- LUT and region-register ordering matters for color correctness. RAMA/RAMB region, shaper LUT, 3D LUT, OGAM LUT, gamut remap, and CSC coefficient registers are typically programmed in ordered sequences by higher-level color-management code.
- Shared HDA/Azalia offsets are not duplicates to remove. They represent different views or fields at the same register address.
- Legacy VGA and Azalia `ix*` entries are indirect indexes, not direct MMIO addresses; using them through a direct MMIO path would target the wrong hardware.
- The HPO HDCP2 block marker has no visible defines in this chunk, and later base-address comments appear without address-block names. Report merging should preserve these generated comments rather than treating them as malformed hand-written code.

## Unresolved Cross-Chunk References

- The `MPCC_OGAM1_MPCC_OGAM_RAMA_REGION_16_17` address macro and earlier OGAM1 control/RAMA definitions are before line 12979.
- The remainder of `azf0endpoint1_endpointind`, including later sink-info, hot-plug, codec status, LPIB, coding type, remote keepalive, and audio interrupt indexes, continues after line 15574.
- Companion mask/shift definitions for all registers are outside this chunk, so field widths, write-clear behavior, and legal values are unresolved here.
- Call sites that sequence OGAM/RMU/CSC/ABM/HDA programming are outside this generated header, so this chunk alone cannot prove timing, locking, or update-order requirements.
- Other generated offset chunks likely contain neighboring HPO/HDCP2 definitions and later Azalia endpoints; those must be merged to reconstruct the complete per-file map.
