# Chunk Research: chunk_26d08f39c94e_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h`
Line range: 1-3029

## Scope

This chunk is the first part of the DCE 10.0 register-address header. It contains the license block, include guard `DCE_10_0_D_H`, and 3004 preprocessor definitions through line 3029. The definitions map symbolic AMD display-engine register names to numeric register offsets. There are no C functions, structs, enums, loops, branches, or runtime data initializers in this range.

The API surface is entirely macro based. Consumers include this header with the paired `dce_10_0_sh_mask.h` field/mask header, then pass `mm...` and `ix...` constants into MMIO or indexed-register access helpers in AMDGPU, PowerPlay, BACO, and Display Core DCE 10.0 code.

## Register Families Covered

- Lines 27-50 define display pipe power-gating and DCPG control/status registers: `mmPIPE0_PG_CONFIG` through `mmPIPE5_PG_STATUS`, `mmDC_IP_REQUEST_CNTL`, `mmDC_PGFSM_*`, `mmDC_PGCNTL_STATUS_REG`, and DCPG test-debug index/data registers.
- Lines 51-115 define backlight PWM and ABM1 adaptive backlight/luma histogram registers, including `mmBL1_PWM_*`, `mmDC_ABM1_*`, histogram result registers `mmDC_ABM1_HG_RESULT_1` through `mmDC_ABM1_HG_RESULT_24`, and ABM test-debug registers.
- Lines 116-1003 define a large CRTC/DCFE timing-generator register map. Most registers have a generic alias, such as `mmCRTC_H_TOTAL`, plus per-instance aliases `mmCRTC0_...` through `mmCRTC6_...`. Covered functions include timing totals, blanking, sync, status counters, snapshots, stereo, trigger controls, update locks, test patterns, master update control, MVP, colors, vertical interrupts, GSL, and CRTC test-debug access.
- Lines 1004-1029 define DAC control, CRC, autodetect, forced output, power, FIFO, and test-debug registers.
- Lines 1030-1159 define display performance monitor registers. Generic `mmPERFCOUNTER_*` and `mmPERFMON_*` names are aliased to `mmDC_PERFMON0_*` and repeated through higher monitor instances, with nonuniform base offsets for global, CRTC-local, and other monitor blocks.
- Lines 1160-1461 define clocking and PLL control under REFCLK, DPREFCLK, AVSYNC, DCCG, DMCU/SMU interrupt control, pixel-rate controls for CRTC0-CRTC5, DP DTO phase/modulo pairs, symbol clock enables, audio DTOs, CPLL reserved registers, PLL reserved registers, and `mmDENTIST_DISPCLK_CNTL`.
- Lines 1462-1524 define DC debug bus output, DMIF/MCIF memory-interface control, pipe arbitration and request limits, indexed debug constants `ixDMIF_DEBUG02_CORE0/CORE1`, RBBMIF timeout/status, DCI memory power/clock/reset controls, and DCI debug/test registers.
- Lines 1525-1939 define general DCIO, UNIPHY, GPIO, pad, backlight PWM, GSL, timer, DVO, DAC macro reserved, and UNIPHY macro reserved registers. This block includes `ixDCIO_DEBUG*` indexed constants and per-UNIPHY aliases `mmDCIO_UNIPHY0_*` through `mmDCIO_UNIPHY6_*`.
- Lines 1940-2319 define DCRX PHY macro reserved registers `mmDCRX_PHY_MACRO_CNTL_RESERVED0` through `...379`.
- Lines 2320-2383 define DPHY macro reserved registers `mmDPHY_MACRO_CNTL_RESERVED0` through `...63`.
- Lines 2384-3029 start the DCP surface and color-pipeline register block. Covered groups include graphics plane enable/control/surface/pitch/offset/window/update/flip/compression registers, overlay plane equivalents, overlay scaler edge pixel control, prescale controls and values, input CSC, output CSC, two communication matrix blocks, denorm, output round/clamp, color key ranges, degamma control, and the start of gamut remap.

## API And Naming Patterns

The public interface is the macro name. Most `mm` symbols are direct MMIO register offsets; `ix` symbols are indexed-register selector values used through an index/data register pair such as `mmDMIF_TEST_DEBUG_INDEX`/`DATA` or `mmDCIO_TEST_DEBUG_INDEX`/`DATA`.

The header exposes two alias styles:

- Generic aliases such as `mmCRTC_H_TOTAL`, `mmGRPH_ENABLE`, and `mmGAMUT_REMAP_CONTROL` point to instance 0 offsets.
- Instance aliases encode the hardware block number, such as `mmCRTC3_CRTC_H_TOTAL` or `mmDCP5_GRPH_ENABLE`. These allow callers to select a specific pipe without applying their own offset arithmetic.

Instance spacing is regular in many blocks but not globally uniform. CRTC0-2 use offsets around `0x1bxx`, `0x1dxx`, and `0x1fxx`, while CRTC3-6 jump to `0x41xx`, `0x43xx`, `0x45xx`, and `0x47xx`. DCP0-2 use `0x1axx`, `0x1cxx`, `0x1exx`, while DCP3-5 use `0x40xx`, `0x42xx`, and `0x44xx`. Some blocks have six instances, some seven, and DMIF request/arbitration symbols expose PIPE6/PIPE7 even though the initial power-gating block only covers PIPE0-PIPE5.

## Control Flow

There is no executable control flow in this chunk. Compile-time inclusion is controlled only by:

- `#ifndef DCE_10_0_D_H`
- `#define DCE_10_0_D_H`

The include guard is opened here and is not closed within this chunk because the source file continues past line 3029. Runtime control flow is created by downstream driver code that chooses which register constant to read, write, poll, or mask.

## State Model

The macros represent hardware state locations rather than software state. Driver state changes happen when external code writes these offsets through MMIO helpers. Important visible state categories include:

- Power and clock state: pipe power gating, DC memory power, DCCG gates, symbol clocks, PLL/CPLL, DISPCLK, REFCLK, and SMU/DMCU interrupt control.
- Display timing state: CRTC totals, blanking windows, sync controls, counters, snapshots, update locks, vertical interrupt positions, stereo, test pattern, and GSL timing.
- Memory fetch state: DMIF/MCIF arbitration, pipe request limits, VMID, tiling, buffer controls, and RBBMIF timeout/status.
- Connector/PHY/pad state: DCIO, UNIPHY, DVO, GPIO, pad strength, AUX, LVTMA power sequencing, and macro reserved registers.
- Pixel pipeline state: graphics and overlay surface addresses, pitch, offsets, compression, update/flip state, color-space conversion, prescale, matrices, clamping, keying, degamma, and partial gamut-remap configuration.

## Dependencies And Consumers

This header depends on no other header in this chunk. Its dependency direction is outward: DCE 10.0 driver files include it for register addresses and usually include `dce_10_0_sh_mask.h` for field masks. Visible repository consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v10_0.c`, `vi.c`, `gfx_v8_0.c`, `gmc_v8_0.c`, `mxgpu_vi.c`, DCE100 display resource/hwseq files, and PowerPlay SMU/BACO code for Tonga, Fiji, Iceland, and Polaris10.

The numeric values must match the ASIC register database used by the rest of the AMDGPU display stack. Related generated headers for DCE 8, 11, 11.2, and later offset-style DCE/DCN headers carry overlapping names with different generation-specific layouts.

## Risks

- Register values are hardware ABI. Any incorrect macro value can redirect driver reads/writes to the wrong hardware register and cause display bring-up failures, clock/power bugs, hangs, or silent display corruption.
- Generic aliases point at instance 0. Code that accidentally uses a generic alias while intending a nonzero instance can program the wrong pipe.
- Instance counts differ by block. CRTC aliases go through CRTC6 in this range, DCP aliases through DCP5, UNIPHY aliases through UNIPHY6, and DMIF exposes PIPE6/PIPE7 controls. Consumers must not infer a single global instance count.
- Indexed `ix...` constants are not MMIO offsets. Treating them like direct `mm...` offsets would target the wrong access path.
- Many `*_RESERVED*` macro names are still meaningful hardware addresses. They should not be removed or renumbered merely because their field purpose is not documented in the name.
- The chunk boundary splits the DCP gamut-remap register sequence, so partial processing of this chunk alone would produce an incomplete DCP color register map.

## Unresolved Cross-Chunk References

- The include guard opened at lines 24-25 is closed in a later chunk.
- The DCP gamut-remap block continues after line 3029. This chunk ends at `mmDCP0_GAMUT_REMAP_C21_C22`; aliases for DCP1-DCP5 for that register and subsequent gamut-remap coefficients begin in the next chunk.
- Additional DCP/LB/BLND/HPD/I2C/audio or later display-register families are outside this chunk and must be reconciled with this first DCP sequence when producing the merged per-file report.
- Field definitions, masks, and shifts are not present here; they are expected in the paired `dce_10_0_sh_mask.h` and in downstream access macros.
