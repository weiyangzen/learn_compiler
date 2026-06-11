## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h` (chunk 1/3)

**Purpose:** Partial MMIO register map header for AMD DCE 10.0 display hardware. It is pure preprocessor data: `#define` names to numeric register offsets, forming the low-level address contract used by display-driver code.

**Important symbols/configuration visible here:**
- Power-gating / display power control:
  - `mmPIPE[0-5]_PG_*`, `mmDC_PGFSM_*`, `mmDCPG_TEST_DEBUG_*`
  - Encodes per-pipe power-gate config/status and DC PGFSM control/debug.
- Backlight / ABM:
  - `mmBL1_PWM_*`, `mmDC_ABM1_*`, `mmABM_TEST_DEBUG_*`
  - Covers PWM duty cycle, adaptive backlight management, histogram/luma sampling, and debug hooks.
- Timing controller / CRTC / DCFE:
  - Large replicated families such as `mmCRTC*_CRTC_H_TOTAL`, `...V_TOTAL...`, `...STATUS...`, `...DOUBLE_BUFFER_CONTROL`, `...CRC*`, `...TEST_PATTERN_*`
  - Pattern shows one logical block replicated across display pipelines `CRTC0` through `CRTC6`, with per-instance base offsets.
- DAC / analog output:
  - `mmDAC_*` block for source select, CRC, autodetect, powerdown, debug.
- Performance monitoring:
  - `mmDC_PERFMON[0-11]_*`, `mmPERFMON_*`
  - Per-block counters/state/debug registers for display performance telemetry.
- Clock generation / DCCG:
  - `mmREFCLK_CNTL`, `mmDPREFCLK_CNTL`, `mmDCCG_*`, `mmPIXCLK*`, `mmDP_DTO*`, `mmSYMCLK*`
  - Controls reference clocks, DTOs, soft reset, gating, PLL/CPLL reserved macro registers.
- Memory/display fetch path:
  - `mmDMIF_*`, `mmPIPE*_MAX_REQUESTS`, `mmMCIF_*`, `mmDCI_*`
  - Register families for display-memory interface arbitration, buffering, VMID, power, debug.
- Display I/O / links / GPIO:
  - `mmUNIPHY*`, `mmDCIO_*`, `mmDC_GPIO_*`, `mmLVTMA_*`, `mmBL_PWM_*`
  - Link muxing, impedance calibration, pad control, GPIO/DDC/HPD, panel power sequencing.
- Pixel-processing / plane programming:
  - `mmDCP[0-5]_GRPH_*`, `mmDCP[0-5]_OVL_*`, `mmINPUT_CSC_*`, `mmOUTPUT_CSC_*`, `mmGAMUT_REMAP_*`, `mmKEY_*`
  - Graphics and overlay plane addresses/pitches/windows, color space conversion, gamut remap, clamping, keying.

**Dependencies:****
- Direct dependencies in this chunk are minimal: include guard plus macro definitions only.
- Practical dependency is on consumer code that includes this header and uses these offsets for MMIO register access. This header alone does not provide field masks, types, or access helpers.

**Integration role:**
- This is effectively ABI-like hardware description data for the AMD DRM display stack.
- The repeated aliasing pattern matters:
  - Generic names like `mmCRTC_H_TOTAL`
  - Instance-qualified names like `mmCRTC0_CRTC_H_TOTAL`, `mmCRTC1_CRTC_H_TOTAL`
- That structure supports common code paths plus per-engine addressing without runtime string mapping.

**Risks / maintenance concerns:**
- Any incorrect offset silently targets the wrong hardware register, so defects here would be severe and hard to debug.
- Heavy aliasing and repetition increase copy/paste or generation drift risk.
- `*_RESERVED*` macro blocks expose undocumented raw address space; they are useful for completeness but weak for human comprehension.
- This chunk is only a partial file view, so visible register families may continue or be paired with related definitions later.

**Study notes:**
- Read this as an address catalog, not behavior documentation.
- The main pattern to learn is block replication by instance:
  - `CRTC0..6`
  - `DCP0..5`
  - `PIPE0..7`
  - `PERFMON0..11`
- The most meaningful functional clusters in this chunk are:
  - timing/CRTC programming
  - plane/surface programming (`GRPH_*`, `OVL_*`)
  - clocking (`DCCG_*`, DTO/PLL symbols)
  - fetch/arbitration (`DMIF_*`, `MCIF_*`)
  - output/link control (`UNIPHY`, `DCIO`, GPIO)
- For later study, pair offsets with the eventual call sites that read/write them; the header itself gives names and topology, not semantics.
