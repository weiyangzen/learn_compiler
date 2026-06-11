## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield mask header for GC 11.5.0 shader/graphics blocks. It contains only preprocessor constants: `__SHIFT` values and corresponding `_MASK` values for fields inside 32-bit GPU registers. There are no functions, types, conditionals, includes, or executable logic in the visible slice.

Important visible register groups:

- GDS/GWS controls: `GDS_OA_VMID4` through `GDS_OA_VMID15`, `GDS_GWS_RESET0/1`, `GDS_GWS_RESOURCE_RESET`, `GDS_COMPUTE_MAX_WAVE_ID`, `GDS_OA_RESET_MASK`, `GDS_OA_RESET`, context-switch counters/status, and `GDS_MEMORY_CLEAN`.
- RAS signature registers under `addressBlock: gc_rasdec`: `RAS_SIGNATURE_CONTROL`, `RAS_SIGNATURE_MASK`, and multiple `RAS_*_SIGNATURE*` full-width signature fields.
- Graphics/depth/color context registers under `addressBlock: gc_gfxdec0`: DB depth/stencil/render controls, PA scissor/viewport/raster registers, CB target/shader/blend/cache/compression controls, SPI pixel shader input controls, and VRS feedback/rate registers.
- Repeated indexed register families are visible for viewports `0..15`, clip rects `0..3`, PS inputs at least `0..30`, and GWS resources `0..63`.

Dependencies and integration role: this header is meant to be included by AMDGPU driver code that programs or decodes GC 11.5.0 registers. Other source files likely combine these masks with register addresses from companion headers and use shifts/masks when constructing command packets, programming hardware state, dumping registers, or validating fields. The constants encode ABI-relevant hardware layout: changing a mask or shift changes the actual bits written to GPU registers.

Risks:

- The file is mechanical and high volume; manual edits are error-prone. A wrong mask/shift can silently program the wrong hardware bit.
- The chunk starts mid-definition and ends mid-definition at `SPI_PS_INPUT_CNTL_30__OFFSET__SHIFT`, so this is not a complete file view.
- Many fields are repeated with near-identical layouts. Copy/paste drift is a real maintenance risk, especially around exceptions: `SPI_PS_INPUT_CNTL_0..19` include `PT_SPRITE_TEX` fields, while `20..29` in the visible chunk omit those fields.
- Masks use `L` suffix constants such as `0x80000000L`; consumers should avoid signedness assumptions and generally operate on fixed-width unsigned values.

Study notes: read this as a hardware contract, not hand-authored business logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Full-width fields such as `*_BASE_256B_MASK`, blend colors, viewport scale/offset, and RAS signatures are raw 32-bit payloads. Multi-field registers like `DB_Z_INFO`, `DB_RENDER_OVERRIDE`, `PA_SC_RASTER_CONFIG`, and `SPI_PS_INPUT_CNTL_*` are the important ones to cross-reference when studying how higher-level driver state is packed into register writes.
