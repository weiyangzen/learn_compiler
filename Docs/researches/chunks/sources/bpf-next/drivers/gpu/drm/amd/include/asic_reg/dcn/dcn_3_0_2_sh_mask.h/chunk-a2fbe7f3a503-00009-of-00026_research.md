## Partial file: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

This chunk is a generated register bitfield map for AMD DCN 3.0.2 display hardware. It contains `#define` constants for register field `__SHIFT` and `__MASK` values, grouped by hardware address block and pipeline instance. Its purpose is not control flow but ABI-stable hardware description: driver code can pack/unpack MMIO register values without hardcoding bit positions.

Important symbol families visible here:
- `CM2_*` and `CM3_*`: color-management blocks for DPP/CM instances 2 and 3. These cover shaper LUT programming, gamma correction (`GAMCOR`), blend gamma (`BLNDGAM`), gamut remap, post-CSC, HDR/3D LUT programming, and memory power controls. The repeated `RAMA`/`RAMB`, `START/END/BASE/OFFSET`, and `REGION_0_1` ... `REGION_32_33` patterns show piecewise-linear LUT region programming with per-channel control.
- `DPP_TOP3_*`: top-level DPP3 clock, reset, CRC, and host-read control bits.
- `CNVC_CFG3_*` and `CNVC_CUR3_*`: converter/cursor configuration for DPP3, including pixel format, expansion/bypass, color keying, CSC coefficients, degamma/dealpha/realpha, and cursor format/color/scaling.
- `DSCL3_*`: scaler programming for DPP3, including coefficient RAM access, tap counts, scale ratios/init phases, line-buffer sizing, overscan, recout/MPC sizes, and memory power.
- `DC_PERFMON13_*` and `DC_PERFMON14_*`: performance counter/perfmon register fields for display perf monitoring blocks.

Dependencies and integration role:
- These macros are intended to be consumed by low-level DRM/AMDGPU display code that writes registers and composes field values with shifts/masks.
- The `addressBlock:` comments are structural hints tying macros to specific IP blocks/instances; surrounding code likely pairs these masks with register offset headers for actual MMIO access.
- Naming is instance-specific (`CM2`, `CM3`, `DSCL3`, `DPP_TOP3`, `CNVC_CFG3`), so integration code must select the right instance header symbols for the target pipe.

Risks and sharp edges:
- This chunk begins and ends mid-definition, so it is not self-sufficient; the first symbol is truncated and the final `DC_PERFMON14_PERFCOUNTER_S...` block is incomplete.
- The file is highly repetitive; copy/paste or generator defects would be hard to spot manually.
- Misusing `_SHIFT`/`_MASK` pairs or mixing instance numbers would silently program wrong hardware bits.
- Many fields are narrow and packed (`NUM_SEGMENTS`, LUT offsets, power states, read/write selectors), so callers must clamp values before shifting.

Study notes:
- Read this as a hardware schema, not handwritten logic.
- The most meaningful patterns are the block prefixes and the recurring LUT programming layout; understanding one `*_RAMA_REGION_*` or `*_3DLUT_*` family generalizes to many others.
- Because the chunk is partial, avoid drawing conclusions about include structure, generation tooling, or all available instances beyond what is named here.
