## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style C header defining `#define` constants for DCN 4.1.0 AMD display/audio hardware register bitfields. It provides `__SHIFT` and `_MASK` macros used to pack, extract, and update MMIO register fields. The visible file region is partial: it begins mid-definition and ends at a truncated `#defin`.

Important symbol families visible:

- `RDPCSTX1_*`, `RDPCSTX2_*`, `RDPCSTX3_*`: Display PHY/PCS transmit control register fields for multiple RDPCSTX instances.
- `*_RDPCSTX_CNTL`, `*_CLOCK_CNTL`, `*_INTERRUPT_CONTROL`: reset, FIFO, clock gate/enable/status, interrupt status/mask/clear fields.
- `*_RDPCSTX_PHY_CNTL0..17`: PHY reset, power gating, lane reset/disable/ready/data enable, TX polarity/termination, link rate/width, PLL/MPLL fractional/SSC/divider controls, generic debug buses, and REXT/boost controls.
- `*_RDPCSTX_PHY_FUSE0..3`: per-lane fuse/calibration fields such as EQ main/pre/post, PLL charge pump, VCO/fine tune, voltage swing, and reference controls.
- `AZCONTROLLER*`, `AZENDPOINT*`, `AZINPUTENDPOINT*`, `AZROOT*`: HDA/Azalia controller and endpoint immediate command, CORB/RIRB, DMA position, wall clock, and response/status bitfields.
- `AZSTREAM0_0` through `AZSTREAM7_0`: repeated output stream descriptor register fields for stream control/status, link position, cyclic buffer length, BDL base address, FIFO size, and audio format.
- Global HDA-style registers: `GLOBAL_CAPABILITIES`, `GLOBAL_CONTROL`, `INTERRUPT_CONTROL`, `INTERRUPT_STATUS`, `STREAM_SYNCHRONIZATION`, `CORB_*`.

Dependencies are purely preprocessor-level: this header supplies constants and depends on consuming C code or helper macros elsewhere to apply masks and shifts to register reads/writes. No functions, types, includes, or executable logic are visible in this chunk.

Integration role: this is hardware ABI surface for the AMDGPU DRM display stack. Consumers likely combine these masks with register address headers and MMIO accessors to control DCN display PHY lanes and HDA audio stream/controller programming. The repeated instance prefixes encode separate hardware blocks while preserving identical field layouts.

Risks and maintenance notes:

- Because the file encodes hardware bit positions, any incorrect mask or shift can cause silent register corruption.
- Some names intentionally produce doubled suffixes such as `..._MASK_MASK` where the hardware field itself is named `*_MASK`; scripts and readers must not “clean up” these names casually.
- Masks vary between byte/word/dword widths, for example `0x00FFL`, `0xFFFFL`, and `0xFFFFFFFFL`; consumers must use the correct register access width.
- The repeated RDPCSTX and AZSTREAM blocks are highly mechanical, so copy-generation errors are plausible but hard to detect by inspection.
- Since this is a partial chunk, include guards, file provenance, neighboring address definitions, and consuming macros are not visible.

Study notes: read each macro as `BLOCK_REGISTER__FIELD__SHIFT` plus `BLOCK_REGISTER__FIELD_MASK`. Multi-lane fields usually repeat every 8 bits for TX lanes 0-3. HDA stream descriptors repeat the same register layout across streams 0-7, while RDPCSTX blocks repeat the same PHY/PCS layout across transmit instances.
