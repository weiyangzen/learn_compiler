# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h/chunk-a45312d6f5fe-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h/chunk-a45312d6f5fe-00002-of-00003_research.md` |
| 3 | 524288-637532 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h/chunk-a45312d6f5fe-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a45312d6f5fe-00001-of-00003`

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

### Chunk 2: `chunk-a45312d6f5fe-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h`

This chunk is a partial register-address map for AMD DCE 10.0 display hardware. It contains only `#define` constants mapping symbolic register names to MMIO offsets, with heavy replication across hardware instances (`DCP0..5`, `DIG0..6`, `DP0..6`, `FMT0..5`, `LB0..5`, etc.). There is no executable logic here; the file’s purpose is to give low-level driver code stable numeric register IDs for programming display blocks.

Important visible symbol groups:
- `mmDCP*`: display pipe/color path registers such as gamut remap (`GAMUT_REMAP_*`), spatial dithering, cursor control/address/position, DC LUT access, regamma LUT programming, CRC/debug, stereo/flip, alpha, and graphics XDMA underflow handling.
- `mmDIG*` / `mmHDMI*` / `mmAFMT*` / `mmTMDS*` / `mmLVDS*`: digital output frontend/backend, HDMI packet/infoframe/audio transport, TMDS control/debug, and lane enable/test hooks.
- `mmDMCU*`: display microcontroller control, firmware RAM access, interrupt routing, and host/uC communication mailboxes.
- `mmDP*` / `mmDP_AUX*`: DisplayPort main-link, training, MSA, secondary packet/audio timing, debug, and AUX channel transaction/DPHY/GTC sync registers.
- `mmFBC*`: frame-buffer compression control/debug/status.
- `mmFMT*`: formatter block clamp, force-output, bit-depth/dither, CRC, and debug registers.
- `mmLB*` / `mmLBV*`: line buffer format, timing, keyer, urgency/buffer status, MVP-related flip/debug.
- `mmSCL*` / `mmSCLV*`: scaler coefficient RAM, tap/filter/ratio/init/update/viewport/overscan/debug registers.
- `mmCOL_MAN*`, `mmINPUT_CSC_*`, `mmOUTPUT_CSC_*`, `mmGAMMA_CORR_*`: color-management, CSC, prescale, denorm clamp, gamma-correction programming.
- `mmUNP_*`: unpacked graphics surface addressing, pitch/window/update/CRC/debug.
- Legacy/VGA-style `mm*` and `ix*` indices near the end: sequencer/CRTC/graphics/attribute/VGA control registers.

Dependencies and integration role:
- This header depends on consumers knowing the register access mechanism; this chunk provides offsets only, not accessors, bitfields, or semantics.
- The repeated per-instance naming pattern is important: generic aliases (`mmCUR_CONTROL`) are paired with explicit instance aliases (`mmDCP0_CUR_CONTROL`, `mmDCP1_CUR_CONTROL`, etc.), which lets higher-level code choose either a default block or a specific hardware pipe.
- `ix*` symbols are indexed subregister/debug selectors rather than flat MMIO addresses, so callers must use the correct indirect-register path when programming them.

Risks and maintenance notes:
- The main risk is using the wrong instance-specific define; many blocks differ only by prefix and offset stride.
- Address-only headers are easy to misuse without matching field-mask headers; this chunk does not expose bit definitions, valid ranges, sequencing requirements, or side effects.
- Several registers relate to firmware RAM, training, CRC/debug, and surface addresses; incorrect programming here would be high impact for display bring-up and hard to debug.
- The file is repetitive and likely machine-generated; manual edits would be error-prone, especially around replicated channel offsets.

Study notes:
- Read this as a hardware block inventory more than as code.
- Group symbols by subsystem when tracing driver behavior: DCP/color path, DIG/HDMI/TMDS output, DP/AUX link, FMT/LB/SCL post-processing, DMCU firmware, and legacy VGA.
- When following call sites, watch for whether code uses generic names, per-instance names, or indirect `ix*` debug selectors; that usually reveals the register programming model.

### Chunk 3: `chunk-a45312d6f5fe-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h`

This chunk is the tail of a generated AMD DCE 10.0 register-definition header. It contains only `#define` constants mapping symbolic register names to numeric offsets, so its purpose is to provide the display driver’s low-level MMIO and indexed-register address vocabulary for this ASIC family.

Important symbol groups visible here:
- `mmBPHYC_PLL*`, `mmPLL_*`, `mmVGA*_PPLL_*`, `mmUNIPHY_*`: clocking/PHY register banks for display PLLs and UNIPHY transmit blocks, with repeated per-instance aliases like `BPHYC_PLL0/1/2` and `BPHYC_UNIPHY0..6`.
- `mmDPG_*`, `mmDMIF_PG*_*`: display pipe/DMIF power-gating and arbitration registers, replicated across pipe instances.
- `mmAZALIA_*`, `ixAZALIA_*`, `mmAZF0STREAM*_*`, `mmAZF0ENDPOINT*_*`: HD-audio/Azalia controller, codec endpoint, stream, CRC, sink-info, and immediate-command register/index spaces.
- `mmBLND*_*`: blender block control/debug/update registers for multiple display pipelines.
- `mmWB_*`, `mmCNV_*`: writeback/conversion block control, CSC, CRC, and debug registers.
- `mmDCFE*_*`, `mmDCFEV_*`: frontend clock/reset/debug and memory-power control.
- `mmHPD*_*`, `mmDC_I2C_*`, `mmGENERIC_I2C_*`: hotplug-detect and display I2C/DDC infrastructure.
- `mmXDMA_*`: XDMA global, master-pipe, and slave-channel control/status registers.

Dependencies and integration role:
- This header is effectively a hardware ABI layer for AMD display code: other driver sources will include it and pair these offsets with MMIO access helpers.
- It likely works alongside companion headers that define field masks/shifts for the same registers; this file only supplies base addresses.
- Repeated aliases show the driver can program either a generic register name or a per-instance form depending on pipe/PLL/endpoint selection logic.

Risks and maintenance concerns:
- Many names intentionally share the same numeric offset (`mmGLOBAL_CAPABILITIES`, `mmMINOR_VERSION`, `mmMAJOR_VERSION`; `mmCORB_*`; `mmIMMEDIATE_COMMAND_*`), so misuse is easy if the access path or register interpretation is wrong.
- The header has no type safety, grouping metadata, or comments; correctness depends entirely on callers choosing the right symbol family and instance.
- Per-instance blocks are highly regular but not identical across all domains, so loop/index code in callers must not assume uniform spacing without checking.
- `ixAZALIA_*` values look like indexed indirect codec/endpoint selectors rather than plain MMIO addresses; confusing `mm*` and `ix*` spaces would be a high-risk bug.

Study notes:
- Read symbol prefixes as structure: `mm` for direct register offsets, `ix` for indexed sub-register/verb-style spaces, block prefixes like `BLND`, `DCFE`, `AZALIA`, `XDMA` for functional ownership.
- The repeated alias pattern is the main navigational aid in this file; understanding one instance usually generalizes to the others.
- Because this is a partial chunk from the file tail, it is best studied together with the corresponding bitfield header and the call sites that read/write these constants.
