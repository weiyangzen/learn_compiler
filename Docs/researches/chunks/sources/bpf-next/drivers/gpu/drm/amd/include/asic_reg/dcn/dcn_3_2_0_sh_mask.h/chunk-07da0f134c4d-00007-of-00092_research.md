## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register bitfield header. It defines `__SHIFT` and `_MASK` macros for display MPC/MPCC hardware registers, with no functions, structs, includes, or executable logic visible.

Important visible register groups:

- `MPCC1`, `MPCC2`, `MPCC3`: compositor control fields for top/bottom selection, OPP routing, blend mode, alpha/gain, stereo/mode control, update lock selection, background color components, OGAM memory power control, and status bits.
- `MPC_*`: global MPC configuration fields for clock gating, soft reset, CRC setup/results, bypass background color, host read rate, DPP/OPP/MPCC/DWB pending status, vertical-update lock sets, and `MPC_DWB0_MUX`.
- `MPCC_OGAM0` through `MPCC_OGAM3`: output gamma/gamut-remap register fields. Each block repeats LUT index/data/control definitions, RAMA/RAMB region start/end/slope/base/offset definitions, region pair tables `0_1` through `32_33`, gamut remap mode/format, and matrix coefficient registers.
- Bitfields are consistently represented as pairs like `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, usually using `L`-suffixed 32-bit hex constants.

Dependencies are implicit rather than declared: this file is meant to be included by AMD DRM display code that writes hardware registers using these symbolic masks and shifts. The path and macro names tie it to DCN ASIC register programming, especially MPC/MPCC compositing, CRC, update locking, OGAM LUTs, and gamut remap setup.

Integration role: this header provides the ABI-like contract between driver code and the GPU register layout. Higher-level display code can compose register values without hardcoding bit positions. The repeated `MPCC_OGAM0..3` and `MPCC0..3` patterns suggest per-pipe or per-compositor instances, but this chunk alone only exposes the macro naming and bit layouts.

Risks:

- Any incorrect mask or shift would cause silent hardware misprogramming; there is no type checking or runtime validation here.
- The repeated generated blocks are easy to edit incorrectly by hand, especially where only the instance number changes.
- Some fields are status/current fields, but the header itself does not encode read-only vs writable semantics.
- The provided chunk begins and ends mid-file, including a truncated final macro line, so completeness and surrounding guards/includes cannot be assessed from this view.

Study notes: read these macros as a hardware register map, not algorithmic code. For any register write, pair the field’s `_MASK` with its `__SHIFT`; for packed registers, multiple fields share a 32-bit word. The OGAM RAMA/RAMB sections are highly regular, so comparing instance blocks is useful for spotting generation errors or hardware layout changes.
