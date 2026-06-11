## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

Partial auto-generated register-field mask header for AMD DCE 12.0 display hardware. This chunk contains only `#define` constants, mostly `__SHIFT` and `_MASK` pairs, grouped by `addressBlock` comments. Its purpose is to provide the bitfield contract consumed by low-level DRM display code when packing/unpacking MMIO register values.

- Important visible regions:
  - `DPRX_DPHY_*` and `DCRX_*`: DisplayPort receive/DPHY status and clock/reset/power controls. Visible fields cover error-threshold flags/acks/masks, sync/deskew/alignment loss, clock-gating, soft reset, light sleep, test clock routing, and many `DCRX_PHY_MACRO_CNTL_RESERVED*` passthrough 32-bit reserved registers.
  - `I2S*`, `SPDIF*`, `CRC_*`, `AZF0*`: audio transport/control fields for I2S/SPDIF, CRC test machinery, and Azalia stream/endpoint indexed register interfaces. The stream and endpoint blocks are highly repetitive, indicating templated per-stream/per-endpoint hardware instances.
  - `DCP0_*`: the largest block here, covering graphics plane enable/control, surface addresses, pitch, offsets, flipping/update state, compression, prescale, input/output CSC matrices, gamut remap, dithering, cursor state, DC LUT/regamma programming, CRC capture, DVMM/PTE controls, GSL sync, stereo flip, XDMA underflow/timeout diagnostics, and surface counters.
  - `LB0_*`: line-buffer/output timing controls including data format, buffer sizing, desktop height, vline/vblank interrupt state, sync reset selection, keyer colors, and urgency/buffer-level status.

- Important symbols/configuration patterns:
  - Every field follows the standard naming scheme `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, intended for bitfield composition against a separate register-address header.
  - `addressBlock:` comments are meaningful navigation markers; they show which hardware sub-block a register belongs to (`dce_dc_dcp0_dispdec`, `dce_dc_lb0_dispdec`, `dce_dc_azf0stream*`, etc.).
  - Indexed interfaces such as `AZF0STREAM*_AZALIA_STREAM_INDEX/DATA` and endpoint index/data pairs expose indirect register access patterns rather than flat register files.
  - Many DCP color-processing registers are matrix or LUT fragments (`*_C11_C12`, `*_PWL_DATA`, region tables), so callers must assemble multi-register programming sequences correctly.
  - `*_INUSE`, `*_PENDING`, `*_TAKEN`, `*_ACK`, `*_MASK`, `*_TYPE` fields indicate handshake/stateful programming rather than simple fire-and-forget writes.

- Dependencies and integration role:
  - This header depends on companion code that knows the MMIO base/register offsets and uses these constants to manipulate fields safely.
  - It is effectively ABI-relevant for the hardware programming interface: changing names or values would break any driver code that relies on exact bit positions.
  - The repetition across streams/endpoints/pipelines suggests shared helper macros or register-access routines elsewhere in the driver are expected to consume these definitions generically.

- Risks:
  - The chunk starts mid-token (`HY_BS_INTERVAL...`), so this is not a clean file boundary; any local interpretation must account for truncation.
  - Reserved fields (`DCRX_PHY_MACRO_CNTL_RESERVED*`, `ZCAL_MACRO_CNTL_RESERVED*`) should not be assigned meaning without external documentation.
  - The header is dense and typo-sensitive; confusing `__SHIFT` values with `_MASK` values, or mixing similarly named primary/secondary/in-use/high-address registers, would cause hard-to-debug hardware faults.
  - Address fields are frequently split low/high (`*_ADDRESS`, `*_ADDRESS_HIGH`), which creates easy bugs around width/packing.
  - Repeated block names (`DCP0`, `LB0`, stream numbers) make copy/paste mistakes likely when adding support for neighboring instances.

- Study notes:
  - Treat this as a lookup table, not logic. The useful exercise is mapping each register family to the pipeline stage it configures: input fetch (`GRPH_*`), color transforms (`CSC`, `DEGAMMA`, `REGAMMA`, `LUT`), cursor, sync/flip, then LB timing/interrupts.
  - For DCP0, the visible sequence reads like a display pipe programming order: surface setup -> flip/update control -> color pipeline -> cursor -> LUT/regamma -> diagnostics.
  - The audio/Azalia blocks are also patterned enough to study by template: one stream/endpoint instance explains the rest.
