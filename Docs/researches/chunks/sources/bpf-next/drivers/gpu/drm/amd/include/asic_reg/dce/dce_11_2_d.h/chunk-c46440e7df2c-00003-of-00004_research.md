## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h` (chunk `chunk-c46440e7df2c-00003-of-00004`)

This chunk is a pure register-definition header for AMD DCE 11.2 display/audio hardware. It contains `#define` macros mapping symbolic register names to fixed MMIO or indexed-register offsets; there is no executable logic here. The visible portion covers a large middle slice of the display pipeline: DP MSE/AUX, DVO, FBC, FMT, line buffer/scaler/color-management blocks, unpackers, VGA legacy registers, display memory interface/pipe governor blocks, Azalia/HDA audio, blending, writeback/conversion, DC front-end, HPD/I2C, CRTCV timing, XDMA, and the start of combo PHY TX controls.

Important symbol patterns:
- `mm...` macros are direct register offsets, usually for MMIO programming.
- `ix...` macros are indexed subregister IDs used through debug/index-data style accessors.
- Many blocks expose a generic alias plus per-instance aliases with identical or stride-shifted offsets, e.g. `mmFMT_*` with `mmFMT0_...` through `mmFMT5_...`, `mmSCL*`, `mmLB*`, `mmDCFE*`, `mmBLND*`, `mmDP_AUX*`, `mmUNP*`, `mmHPD*`.
- The chunk shows repeated structural families:
  - DP transport/debug: `mmDP*_DP_MSE_*`, `mmDP*_DP_TEST_DEBUG_*`, `mmDP_AUX*_AUX_*`
  - Output formatting: `mmFMT_*` clamp, dither, CRC, stereo, debug
  - Buffering/scaling/color: `mmLB*`, `mmLBV*`, `mmSCL*`, `mmSCLV*`, `mmCOL_MAN*`
  - Surface fetch/unpack: `mmUNP*_UNP_GRPH_*`
  - Pipe/memory arbitration: `mmDPG_*`, `mmDPGV*_*`
  - Audio codec/controller: `mmAZALIA_*`, `mmAZF0STREAM*_*`, `mmAZF0ENDPOINT*_*`, many `ixAZALIA_*`
  - Legacy/compatibility: VGA sequencer/CRTC/attribute/graphics register aliases
  - Timing/blending/writeback/front-end: `mmBLND*`, `mmBLNDV*`, `mmCRTCV*`, `mmWB_*`, `mmCNV_*`, `mmDCFE*`, `mmDCFEV*`
  - External interface/control: `mmDC_HPD_*`, `mmDC_I2C_*`, `mmGENERIC_I2C_*`, `mmXDMA_*`

Dependencies and integration role:
- This file is data-only infrastructure for low-level driver code that reads/writes hardware registers by symbolic name.
- The per-instance naming and regular address strides make it suitable for display-pipeline code that selects a pipe/link/engine and programs the matching register bank.
- It is ABI/binary-tooling critical: these constants must exactly match ASIC register layout, or display/audio bring-up, scaling, hotplug, audio transport, or DMA paths will misprogram hardware.

Notable risks visible from the chunk:
- Many names intentionally alias the same numeric offset in different addressing contexts, e.g. generic vs instance-specific registers, and overlapping HDA register views such as `mmGLOBAL_CAPABILITIES`, `mmMINOR_VERSION`, and `mmMAJOR_VERSION` all at `0x0`. Callers must use the right access path/context.
- The file provides offsets only, not bitfields or semantics, so misuse risk is high without matching field definitions and block-level programming sequences.
- Instance-heavy naming (`0..5`, `0..1`, `0..8`) creates easy off-by-one/wrong-pipe mistakes when mapping logical display objects to hardware blocks.
- Because this is a partial chunk, some blocks begin or end mid-table; do not infer completeness of any register family from this excerpt alone.

Study notes:
- Read this header as a hardware address map, not as logic.
- Learn the naming convention first: block prefix (`FMT`, `SCL`, `LB`, `UNP`, `AZALIA`, `XDMA`) + instance number + functional register name.
- The visible organization mirrors the display pipeline: input fetch/unpack -> line buffer/scaler -> color management -> blend/format -> output transport, with side blocks for hotplug, I2C/AUX, audio, and debug.
- For reverse-engineering or driver tracing, these macros are most useful when grouped by block family and compared for stride patterns across instances.
