# Chunk Research: chunk_037204f3bb38_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h`
Line range: 1-3030

## Scope

This chunk is the opening portion of the DCE 11.2 register-address header. It contains the license block, include guard start, and 3,005 preprocessor constants mapping AMD display-controller register names to numeric MMIO or indexed-register addresses.

The range is declarative only: it defines `#define` symbols such as `mmCRTC_H_TOTAL`, `mmDCCG_AUDIO_DTO0_PHASE`, `mmDC_GPIO_HPD_MASK`, and `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED156`. It does not contain functions, structs, enums, field masks, or executable code. Bitfield masks and shifts for these addresses are expected in the paired `dce_11_2_sh_mask.h` header, not in this chunk.

## APIs And Data Defined

- Header guard: `DCE_11_2_D_H` begins at the top of the file and remains open past this chunk.
- Power-gating and display-core power-management registers:
  - `mmPIPE0_PG_CONFIG` through `mmPIPE5_PG_STATUS`.
  - `mmDCPG_INTERRUPT_STATUS`, `mmDCPG_INTERRUPT_CONTROL`, `mmDCPG_INTERRUPT_CONTROL2`.
  - `mmDC_IP_REQUEST_CNTL`, `mmDC_PGFSM_*`, `mmDC_PGCNTL_STATUS_REG`, and DCPG debug index/data registers.
- Backlight and adaptive backlight management registers:
  - `mmBL1_PWM_*` for PWM levels, duty cycle, ABM control, sampling, and lock.
  - `mmDC_ABM1_*` for ABM coefficients, thresholds, histogram/luma-stat collection, sample rates, histogram result bins, overscan pixel value, and master lock.
  - `mmABM_TEST_DEBUG_INDEX` and `mmABM_TEST_DEBUG_DATA`.
- CRTC register address aliases:
  - Base aliases such as `mmCRTC_H_TOTAL`, `mmCRTC_V_TOTAL`, `mmCRTC_CONTROL`, `mmCRTC_STATUS`, `mmCRTC_INTERRUPT_CONTROL`, color registers, vertical interrupt registers, CRC windows/data, external timing sync, static screen, 3D, GSL, and test debug registers.
  - Per-instance aliases for CRTC0 through CRTC5. For each logical CRTC register, the chunk maps the six instances to separate address ranges: CRTC0 around `0x1bxx`, CRTC1 around `0x1dxx`, CRTC2 around `0x1fxx`, CRTC3 around `0x41xx`, CRTC4 around `0x43xx`, and CRTC5 around `0x45xx`.
- DAC and performance-monitor registers:
  - `mmDAC_*` covers DAC enable/source, CRC, sync tristate, autodetect, forced output/data, powerdown, comparator, DFT, FIFO, and debug registers.
  - `mmPERFCOUNTER_*` and `mmPERFMON_*` define shared perf counter registers plus aliases for `DC_PERFMON0` through `DC_PERFMON13` across multiple display blocks.
- Display clock, PLL, and DCCG registers:
  - Reference/display/DP clock controls, AVSYNC/GTC/DS DTO controls, SMU/DMCU interrupt controls, clock-gate controls, PHYPLL pixel-rate controls, DP DTOs for CRTC0-5, SYMCLK enables, audio DTO controls, DCCG debug registers, and `mmDENTIST_DISPCLK_CNTL`.
  - Repeated reserved macro blocks for CPLL0-3 and PLL0-2 (`mmCPLL_MACRO_CNTL_RESERVED*`, `mmPLL_MACRO_CNTL_RESERVED*`, and `mmDCCG_*` instance aliases).
- DMIF, DVMM, MCIF, RBBMIF, DCI, and pipe-buffer address constants:
  - Global DMIF status/control/debug, per-pipe arbitration/max-request/buffer-control registers, DVMM PTE/fault/control registers, MCIF control/VMID/memory registers, RBBMIF timeout/status, and DCI clock/memory-power/reset/debug registers.
- DCIO, GPIO, and output/link registers:
  - Generic DCIO registers, UNIPHY link and channel crossbar controls, impedance calibration, pinstraps, DVO/LVTMA/backlight PWM, GSL/swaplock, GPU timer, soft reset, DPCS interrupts, semaphores, and DCIO debug indexed constants.
  - GPIO groups for generic, DDC1-6, DDCVGA, sync, genlock, HPD, power sequencing, I2C pad, I2S/SPDIF, AUX, HPD control, and receiver enable.
- UNIPHY reserved macro matrix:
  - The chunk starts a large repeated matrix at line 1625. Each `mmUNIPHY_MACRO_CNTL_RESERVED<N>` base alias is paired with per-instance `mmDCIO_UNIPHY0` through `mmDCIO_UNIPHY7` aliases.
  - The visible matrix covers `RESERVED0` through the first instance of `RESERVED156`. The remaining aliases for `RESERVED156` and later reserved entries continue after this chunk.
- Indexed-register constants:
  - A smaller number of `ix*` constants appear for debug or indirect register indexes, including `ixDMIF_DEBUG02_CORE0`, `ixDMIF_DEBUG02_CORE1`, `ixIDDCCIF02_DBG_DCCIF_C`, `ixIDDCCIF04_DBG_DCCIF_E`, `ixIDDCCIF05_DBG_DCCIF_F`, and `ixDCIO_DEBUG*`.

## Control Flow

There is no runtime control flow in this chunk. The macros are expanded by C preprocessor consumers into numeric register addresses used by register access helpers elsewhere in the AMDGPU/display code.

The implied runtime flow is:

1. DCE 11.2-specific source files include this header and the paired mask header.
2. Higher-level register helper macros or functions, such as direct `RREG32`/`WREG32` paths or display-core register tables, select a macro by block and instance.
3. The selected numeric address is used for MMIO access, indirect indexed access, or generated register-table initialization.

The CRTC and UNIPHY groups encode instance selection in the macro name rather than in code here. For example, a generic CRTC register can be referred to through a base alias or through a per-instance alias, while consuming code decides which instance is active.

## State And Data Effects

- The header itself has no storage, no initialization, and no state mutation.
- Runtime state effects occur only when consumers use these constants to read or write hardware registers.
- The constants address display-pipeline state including power gating, backlight/ABM state, timing-generator programming, interrupts, CRC/debug capture, display/performance counters, clocks and PLLs, memory interface state, GPIO/HPD/DDC/AUX controls, and link/PHY configuration.
- Correct behavior depends on address identity:
  - Some aliases intentionally share values, such as `mmCRTC_H_TOTAL` and `mmCRTC0_CRTC_H_TOTAL`.
  - Per-instance aliases intentionally follow block-specific strides that are not uniform across all blocks.
  - Reserved macro entries are still addressable hardware registers and may be used by low-level bring-up, diagnostics, or generated register sequences even though names do not describe bit semantics.

## Dependencies

- Primary consumers include DCE 11.2 display and power-management code. Visible include sites in this repository include:
  - `sources/linux/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce112/dce112_hwseq.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dce112/dce112_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce112/dce112_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/vegam_smumgr.c`
- The paired semantic dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`, which supplies register-field shifts and masks for these address names.
- Register access depends on AMDGPU/display helper infrastructure outside this chunk, including MMIO read/write helpers, generated register-list macros, block-instance macros, and display-core hardware sequencing code.
- This header is part of a family of ASIC register headers. Adjacent versions such as `dce_11_0_d.h`, `dce_8_0_d.h`, and `dce_12_0_offset.h` expose similar names with version-specific addresses and, for newer offset headers, base-index metadata.

## Risks And Invariants

- This is likely generated hardware collateral. Manual edits are high risk because a one-nibble address change can redirect reads/writes to unrelated display hardware.
- Alias equality is intentional and must be preserved. Generic aliases commonly equal the instance-0 address; changing only one name in an alias group would create inconsistent behavior between generic and instance-specific call sites.
- Instance mapping is an invariant. CRTC0-5, perfmon0-13, CPLL/PLL instances, and UNIPHY0-7 aliases encode hardware layout in macro names. Reordering or normalizing them mechanically could break register access.
- The chunk boundary splits a logical UNIPHY reserved-register group. Line 3030 contains only `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED156`; the aliases for UNIPHY1-7 and subsequent reserved entries are outside the requested range.
- Address constants use hexadecimal integer literals without type annotations. They rely on existing register-access helper expectations for address units and base selection; consumers must not reinterpret them as byte offsets without checking the local access convention.
- The `ix*` constants are not MMIO addresses in the same sense as `mm*` constants. Confusing indexed debug-register identifiers with direct register offsets would cause incorrect accesses.
- Because field masks are separate, this chunk alone is insufficient to validate whether a write preserves reserved bits or uses legal field values.

## Unresolved Cross-Chunk References

- The include guard closing `#endif` is outside this chunk.
- The rest of the UNIPHY reserved macro matrix continues after line 3030, starting with the remaining `RESERVED156` instance aliases.
- Later portions of this same header define additional DCE 11.2 register address groups not visible here.
- The paired `dce_11_2_sh_mask.h` field definitions are outside this source range, so bit-level semantics for the visible addresses are unresolved here.
- The generated source or register database used to produce this header is not visible in the chunk.
- Runtime register access patterns, sequencing requirements, locking, polling, and hardware workarounds are in consuming C files and display-core helper headers, not in this declarative address range.
