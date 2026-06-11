## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`

This chunk is a generated register bitfield header for AMD DCN 2.0.1 display hardware. It contains only preprocessor constants: `__SHIFT` and `__MASK` macros for programming per-register fields. The visible slice spans multiple address blocks and pipeline instances, mainly `DSCL2`/`CM2` and `DPP3` sub-blocks (`DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, `CM3`).

Important symbol groups visible here:
- `DSCL2_*` and `DSCL3_*`: scaler/line-buffer/output-buffer control. Notable fields include scale ratios (`0x07FFFFFF` width), init frac/int splits, tap counts, overscan, recout/mpc geometry, buffer format, and memory power control/status.
- `CM2_*` and `CM3_*`: color-management blocks. These expose ICSC matrices, gamut remap matrices, bias terms, degamma/blend-gamma/shaper/3D LUT programming interfaces, LUT index/data/write-enable controls, many region descriptors, and memory power state bits.
- `DPP_TOP3_*`: top-level DPP clock gating, soft reset, CRC capture, and host read throttling.
- `CNVC_CFG3_*` / `CNVC_CUR3_*`: format conversion, FP bias/scale, color keying, alpha LUT, and cursor control/color/FP scaling.

Dependencies and integration role:
- This header is data-only and intended for C driver code that assembles register values by shifting/masking raw field values into MMIO register words.
- The `addressBlock:` comments partition fields by hardware submodule, which helps correlate them with matching register-offset definitions and per-pipe programming sequences.
- The duplicated suffixes (`2`, `3`) indicate per-instance register layouts for different DPP/DSCL/CM pipelines rather than reusable typed abstractions.

Risks:
- No type safety or range enforcement; callers must ensure values fit the declared masks.
- The file is highly repetitive, so copy/paste or generation mismatches between pipe instances are easy to miss.
- Power-control/status and `*_UPDATE_PENDING` fields are sequencing-sensitive; incorrect ordering in consumer code could leave hardware in transitional states.
- LUT and region programming is especially error-prone because many fields encode compact offsets/segment counts with similar names but different blocks (`DGAM`, `BLNDGAM`, `SHAPER`, `3DLUT`).

Study notes:
- Treat this as an ABI-facing hardware contract: names encode block, instance, register, field.
- Repeated patterns are useful anchors: geometry/scaling in `DSCL*`, colorspace/gamma/HDR in `CM*`, pipe reset/CRC in `DPP_TOP*`, format/cursor in `CNVC*`.
- When reading driver code against this header, look for helper macros/functions that combine `MASK`+`SHIFT`; that is where the actual programming semantics will appear.
