## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

Partial-view register bitfield header for AMD DCN 1.0 display hardware. Its purpose is to provide compile-time `__SHIFT` and `__MASK` macros for MMIO register fields, not behavior. The include guard is `_dcn_1_0_SH_MASK_HEADER`. The file is structured by `addressBlock` comments, which act as the only visible grouping metadata in this chunk.

Important visible symbol families:
- HDA/Azalia audio controller macros: `AZCONTROLLER0_*`, `CORB_*`, `RIRB_*`, `IMMEDIATE_COMMAND_*`, DMA/wall-clock fields. These cover command/output ring buffers, immediate codec verbs, interrupt/status bits, and DMA position buffers.
- HDA stream descriptor macros: `AZSTREAM{0..7}_{0,1}_OUTPUT_STREAM_DESCRIPTOR_*`. Repeated per stream instance, with common fields for reset/run, IOC/error bits, `STREAM_NUMBER`, audio `FORMAT`, buffer length, last valid index, FIFO size, and BDL base addresses.
- VGA block macros: `VGA_*`, `D{1..6}VGA_CONTROL`, classic indexed register helpers like `CRTC8_*`, `SEQ8_*`, `ATTR*`, `DAC_*`. These expose legacy VGA rendering, memory aperture, interrupt, and display-source selection controls.
- DCCG/display clock macros: `PHYPLL*`, `PIXCLK*`, `DP_DTO*`, `OTG*_PIXEL_RATE_CNTL`, `DCCG_*`, `REFCLK_*`, `SYMCLK*`, `AOMCLK*`, `MIPI_*`. These cover pixel-clock resync, DTO phase/modulo programming, clock gating, soft reset, performance monitor enables, and VSYNC counter/latch controls.

Dependencies and integration role:
- This header depends on matching register-address headers elsewhere; by itself it only defines field encodings.
- It is meant to be consumed by AMD DRM display code that reads/writes registers through helper macros/functions, typically combining register addresses with these shift/mask constants.
- The macros form a hardware-facing contract: changing names or values would break low-level register programming.

Risks and gotchas:
- Many macros are duplicated in instance-specific and generic forms (`AZCONTROLLER0_*` vs `CORB_*`, `AZENDPOINT0_*` vs `AZENDPOINT_*`), which raises collision/misuse risk if callers mix naming families incorrectly.
- The stream and OTG sections are highly repetitive; copy/paste or wrong-instance bugs are an obvious maintenance hazard.
- Base-address fields frequently expose “unimplemented bits” plus aligned address bits, e.g. lower address fields shifted by `0x7`; callers must preserve alignment and not treat these as raw byte addresses.
- Literal suffixes use `L`, so consumers need to be careful with type width/sign behavior when composing 32-bit register values on different architectures.
- This looks generated rather than hand-authored; manual edits are risky because consistency across hundreds of macros matters more than local readability.

Study notes:
- Read each field as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; the intended usage is extract/set bitfields, not standalone constants.
- The `addressBlock` comments are the best guide to hardware sub-IP boundaries in this chunk: HDA audio, VGA, then DCCG.
- Repetition across `AZSTREAM*`, `OTG*`, `PHYPLL*`, and `SYMCLK*` suggests driver code likely programs these blocks with per-instance loops/tables.
- For audio-format research, `*_OUTPUT_STREAM_DESCRIPTOR_FORMAT` is the key visible cluster; for display clocking, the `DP_DTO*`, `OTG*_PIXEL_RATE_CNTL`, and `PHYPLL*_PIXCLK_RESYNC_CNTL` groups are the main anchors.
