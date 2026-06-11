## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header. It contains only C preprocessor constants: `__SHIFT` and `_MASK` definitions for MMHUB MMEA3/MMEA4 registers. There are no functions, types, includes, or executable logic visible here. The file’s role is hardware ABI support: C driver code can compose, update, or decode 32-bit MMIO register fields without hardcoding bit positions.

Important symbol groups visible:

- `MMEA3_ADDRDEC2_*`: address decoder base, mask, config, bank/row/column select, and rank-map select fields for chip-select pairs `CS01`, `CS23`, and secure CS variants.
- `MMEA3_ADDRNORM*`: normalized DRAM/GMI addressing controls, masking, and mega-control address fields.
- `MMEA3_IO_*`: IO read/write client-to-group maps for CID 0-31, combine flush timers, group burst limits, priority aging/queuing/fixed/urgency controls, urgency masks, and priority quantization thresholds.
- `MMEA3_SDP_*`: SDP arbitration, final arbitration limits, read-only VC flags, DRAM/GMI/IO priorities, credits, tag reserves, VC credit reserves, and request controls.
- `MMEA3_EDC*`, `MMEA3_DSM*`, `MMEA3_ERR_STATUS`: error-detection counters, error injection/test controls, EDC mode, fatal/error status, and interrupt/busy behavior bits.
- `MMEA3_CGTT_CLK_CTRL`, `MMEA3_MISC`, `MMEA3_MISC2`, `MMEA3_MISC_AON`: clock gating, arbitration policy, link manager, request blocking, and always-on miscellaneous controls.
- `MMEA4_*`: begins `addressBlock: mmhub_ea_mmeadec4`, repeating a similar structure for MMEA4, split across DRAM and GMI read/write paths: client-to-group maps, group-to-VC maps, lazy accumulation, CAM control, page burst limits, priority coefficients, urgency masking, quantization thresholds, and normalized address range registers.

Dependencies are implicit rather than textual. Consumers must include this header and use the constants with register read/write helpers elsewhere. The naming convention pairs each register field with a shift and mask, for example `MMEA4_ADDRNORM_BASE_ADDR0__BASE_ADDR__SHIFT` plus `MMEA4_ADDRNORM_BASE_ADDR0__BASE_ADDR_MASK`. The visible chunk does not show register offsets, helper macros, or the code that applies these masks.

Integration-wise, this header is a low-level contract between the AMD DRM driver and MMHUB 1.7 hardware. The constants likely feed initialization, diagnostics, performance counter setup, address decoding, arbitration tuning, and error handling paths. Because the values encode actual hardware bit layouts, they are ABI/binary-tooling relevant even though they are “just” macros.

Risks and gotchas:

- Exact mask/shift values are critical; a one-bit error can silently program the wrong hardware field.
- The chunk starts mid-definition, so nearby context such as include guards or earlier MMEA3 definitions is unavailable.
- Many patterns are repetitive but not identical; for example GMI CAM control adds `PAGEBASED_CHAINING`, while DRAM CAM control shown here does not.
- Some fields look side-effectful, such as `CLEAR`, `CLEAR_ALL`, `CLEAR_ERROR_STATUS`, `ENABLE_ERROR_INJECT`, and request blocking controls. Driver writes must preserve unrelated bits carefully.
- Masks use `L`-suffixed constants; users should be aware of C integer width/sign behavior when combining with wider register types.

Study notes: read these definitions by register family first, then by repeated field layout. CID maps pack sixteen 2-bit groups per 32-bit register. Group priority/urgency coefficients are typically 3-bit fields. Threshold and burst registers often pack four 8-bit values. Address normalization base/limit registers use low control bits plus high address fields starting at bit `0xc`. This regularity makes the file easy to scan, but also easy to mis-edit mechanically.
