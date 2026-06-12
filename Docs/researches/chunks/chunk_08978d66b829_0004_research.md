# Chunk Research: chunk_08978d66b829_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 7707-10284

## Scope

This chunk is a generated DCN 3.1.6 ASIC register offset header segment. It contains preprocessor constants only: each hardware register macro has a matching `_BASE_IDX` macro. There are no C functions, structs, runtime branches, or direct reads/writes in this range.

The chunk defines 1,193 register offset names and 1,193 matching base-index names, for 2,386 `#define reg...` macros. These symbols are consumed by AMDGPU display code through register-list tables and register access helpers elsewhere in the driver.

## APIs And Register Families

The public surface is the macro namespace exported by this header:

- `regMPC_OUT2_*`, `regMPC_OUT3_*`, and `regMPC_OCSC_TEST_DEBUG_*` continue the MPC output CSC block from the previous chunk. This slice begins mid-block at `regMPC_OUT2_CSC_C11_C12_A` and includes output 2/3 matrix coefficients, A/B coefficient banks, CSC mode for output 3, and OCSC test debug index/data registers.
- `dce_dc_mpc_mpc_rmu_dispdec` starts at line 7763 and defines `regMPC_RMU_*`, `regMPC_RMU0_*`, and `regMPC_RMU1_*`. It covers RMU control and memory power, shaper LUT programming, RAM A/B region tables, 3D LUT index/data/read-write controls, normalization factors, output offsets, gamut remap mode, coefficient sets, and debug index/data.
- `dce_dc_opp_abm0_dispdec` through `dce_dc_opp_abm3_dispdec` define four repeated ABM instances. Each instance exposes backlight/PWM programming, current and target backlight levels, luminance gain LUT access, test/debug controls, pipe selection, master lock, and VBI-related registers.
- `dce_dc_opp_dpg[0-3]_dispdec`, `dce_dc_opp_fmt[0-3]_dispdec`, `dce_dc_opp_oppbuf[0-3]_dispdec`, `dce_dc_opp_opp_pipe[0-3]_dispdec`, and `dce_dc_opp_opp_pipe_crc[0-3]_dispdec` define repeated OPP pipe resources: display pattern generator, format clamp/control, output pixel processor buffers, pipe control, and pipe CRC result registers.
- `dce_dc_opp_dscrm[0-2]_dispdec` defines DSC forward configuration registers for three DSCRM blocks. `dce_dc_opp_opp_top_dispdec` adds top-level OPP clock/ABM control. `dce_dc_opp_opp_dcperfmon_dc_perfmon_dispdec` defines `DC_PERFMON16` performance counter registers.
- `dce_dc_optc_odm[0-3]_dispdec` defines ODM input mux/global control registers and input CRC/debug registers for four ODM instances.
- `dce_dc_optc_otg[0-3]_dispdec` defines four full OTG timing-generator instances. Each instance includes horizontal/vertical totals, blanking and sync timing, startup/vupdate/vready parameters, master enable/update lock, trigger and global sync controls, dynamic refresh-rate registers, CRC windows/results, stereo/interlace/status/snapshot/readback, flow control, and spare registers.
- `dce_dc_optc_optc_misc_dispdec` defines misc OPTC/DWB/GSL selects and test/debug control. `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec` defines `DC_PERFMON17` performance counter registers.
- `dce_dc_dio_hpd[0-4]_dispdec` defines five HPD interrupt/status/filter blocks.
- `dce_dc_dio_dp0_dispdec` defines DP0 link, stream, PHY, MSA, secondary packet, DSC, MST/MSE, MSO, ALPM, GSP, and debug/status registers.
- `dce_dc_dio_dig0_dispdec` defines DIG0 HDMI/TMDS/AFMT front-end/back-end control, packet/audio/ACR/infoframe, CRC/test-pattern, FIFO, and disable/version registers.
- `dce_dc_dio_dp1_dispdec` starts near the end of the chunk and defines the first part of DP1, ending at `regDP1_DP_SEC_FRAMING3`.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time symbol substitution:

1. Driver source includes this offset header, usually together with matching mask/shift headers.
2. Register tables reference `reg...` macros for address offsets and `_BASE_IDX` macros for selecting the MMIO base aperture.
3. Register access wrappers combine the base index and offset to issue actual MMIO reads/writes.

The repeated instance naming (`ABM0` through `ABM3`, `OTG0` through `OTG3`, `HPD0` through `HPD4`, `DP0`/`DP1`) is the primary mechanism by which higher-level driver code selects a hardware block instance.

## State

The header itself owns no mutable state. It names hardware state held in display engine registers:

- MPC/RMU color pipeline state: CSC matrices, shaper LUTs, 3D LUTs, gamut remap coefficients, and RMU memory power controls.
- OPP state: ABM/backlight configuration, pattern generator mode, output format controls, buffers, pipe routing, CRC capture, DSC forwarding, and OPP-level clocks.
- OPTC state: ODM routing, OTG timing counters, frame/vblank/vsync timing, update locks, CRC windows/results, dynamic refresh rate, stereo/interlace modes, and performance counters.
- DIO state: HPD interrupt/filter state, DisplayPort link/PHY/stream/secondary-packet state, HDMI/TMDS packet/audio state, and DIG enable/status.

All `_BASE_IDX` values in this slice are numeric constants. Most MPC/OPP/OPTC definitions use base index `3`; DIO HPD/DP/DIG definitions use base index `2`.

## Dependencies

This chunk depends on the broader generated DCN register contract:

- Adjacent chunks provide the preceding and following parts of the same header, including the beginning of the MPC OCSC block before line 7707 and the rest of DP1 after line 10284.
- Matching mask/shift headers are required to interpret bitfields for these offsets. This file only identifies register addresses and base apertures.
- AMD display driver code depends on exact macro spelling and exact numeric values. These names are likely used in per-generation register lists, for example `*_regs` or `*_shift`/`*_mask` table construction.
- Register programming code must understand hardware sequencing rules not present here, such as update locks around OTG timing changes, ABM master locks, LUT index/data ordering, and HPD interrupt handling.

## Risks

- The chunk starts and ends inside larger logical blocks. Treating this range as standalone can hide that `regMPC_OUT2_CSC_MODE` is before this chunk and that the DP1 block continues after it.
- Manual edits are high risk because the file is generated and downstream code relies on exact offsets. A typo in either a register macro or `_BASE_IDX` macro can silently redirect MMIO access.
- Instance blocks are highly repetitive but not always perfectly contiguous in address space. Copy/paste assumptions across ABM/OPP/OTG/DP instances should be checked against the generated values.
- The address-block comments include base addresses, but the macros already contain final offsets used by the driver. Consumers should not add the comment base a second time unless the surrounding access layer explicitly expects relative offsets.
- Base index changes are architectural, not cosmetic. Mixing base index `2` DIO registers with base index `3` display-core registers would access the wrong aperture.

## Unresolved Cross-Chunk References

- Lines before 7707 contain the start of the MPC OCSC register family, including earlier `MPC_OUT0`, `MPC_OUT1`, and the missing `regMPC_OUT2_CSC_MODE` entry for the output-2 coefficients visible here.
- Lines after 10284 contain the remainder of `dce_dc_dio_dp1_dispdec`, including later DP1 secondary-packet, MST/MSE, DSC, MSO, ALPM, and GSP registers if the DP1 layout mirrors DP0.
- The file-level header guard, generation provenance, and earlier address-block ordering are outside this chunk.
- Bitfield meanings for every register in this range are unresolved here and must be read from the corresponding DCN 3.1.6 mask/shift header or hardware register specification.
