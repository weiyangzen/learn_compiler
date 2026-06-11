## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCE 12.0 display hardware. It defines `__SHIFT` and `__MASK` macros for VGA-era CRT controller, graphics controller, and attribute controller registers, so driver code can pack/unpack register fields without hardcoding bit positions inline.

Important visible symbol groups:
- `CRT17` to `CRT22`: CRT controller fields such as `CRTC_SYNC_EN`, `LINE_CMP`, and graphics latch/decoder bits.
- `GRA00` to `GRA08` under `addressBlock: vgagrphind`: graphics controller controls for set/reset, color compare, rotate/function select, read/write mode, addressing mode, and bit mask handling.
- `ATTR00` to `ATTR14` under `addressBlock: vgaattrind`: attribute controller palette entries plus mode/config fields like `ATTR_GRPH_MODE`, `ATTR_BLINK_EN`, `ATTR_MAP_EN`, and color select bits.
- Naming convention is consistent: `REGISTER__FIELD__SHIFT` gives bit offset, `REGISTER__FIELD_MASK` gives the masked bit range.

Dependencies and integration role:
- This header is data-only and depends on consuming C code to apply masks/shifts during MMIO or indexed-register programming.
- It likely pairs with separate register-address headers for the same ASIC family; this file only exposes field layout, not register offsets or access helpers.
- The `addressBlock` comments indicate how higher-level driver code should mentally group these macros by indexed VGA sub-block.

Risks:
- No type safety or helper abstractions; misuse of mask vs. shifted value is easy.
- Hardware-facing constants are brittle: any ASIC-generation mismatch would silently program wrong bits.
- The chunk begins mid-token (`T16__V_BLANK_END__SHIFT`) and ends at `#endif`, so this is clearly a partial view; do not assume completeness of the CRT block from this snippet alone.

Study notes:
- Treat this as ABI-adjacent hardware contract data rather than logic.
- When reading call sites, look for the common pattern `(value << ...__SHIFT) & ..._MASK` or masked extraction via `(... & ..._MASK) >> ...__SHIFT`.
- The visible blocks map closely to legacy VGA semantics, which is useful context when tracing compatibility/display-init paths in the AMD DRM driver.
