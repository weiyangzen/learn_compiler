## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

Partial view of an AMD GPU MMHUB 1.8.0 register shift/mask header. The visible chunk is entirely C preprocessor definitions for register bitfields, not executable code: each register field has a `__SHIFT` and/or `_MASK` macro using 32-bit hex constants with `L` suffix.

Important visible register families:

- `MMEA0_*`: completes a large block for MMEA0 GMI/IO arbitration, priority, urgency, SDP, perf counter, error, DSM, clock, and EDC controls.
- `MMEA1_*`: starts `addressBlock: aid_mmhub_ea_mmeadec1`, mirroring many MMEA0-style definitions for DRAM/GMI/IO client-to-group maps, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, and priority policy.
- Repeated patterns:
  - `*_CLI2GRP_MAP0/1`: maps client IDs `CID0..CID31` into 2-bit groups.
  - `*_GRP2VC_MAP`: maps four groups to 3-bit virtual channels.
  - `*_PRI_AGE`, `*_PRI_QUEUING`, `*_PRI_FIXED`, `*_PRI_URGENCY`: priority arbitration coefficients and modes.
  - `*_PRI_URGENCY_MASKING`: one mask bit per `CID0..CID31`.
  - `*_PRI_QUANT_PRI1/2/3`: four 8-bit thresholds per register.
  - `MMEA0_SDP_*`: SDP arbitration, burst limits, read-only VC flags, credits, tag reserves, request controls.
  - `MMEA0_*_ERR_STATUS_*`: corrected/uncorrected error status layouts with address, memory ID, ECC/parity/info/count fields.
  - `MMEA0_DSM_*`: memory diagnostic/single-write/error-injection controls.
  - `MMEA0_CGTT_CLK_CTRL`, `MMEA0_EDC_MODE`, `MMEA0_MISC*`: clock gating, error-detection, throttling, request blocking, and miscellaneous arbitration policy fields.

Dependencies are purely preprocessor-level in the visible chunk. There are no includes, structs, enums, inline helpers, or functions here. Consumers must supply register access code and use these constants to pack/unpack hardware register values.

Integration role: this file is ABI/binary-tooling relevant because the constants encode hardware register layouts. Driver code writing MMHUB registers must use matching shifts and masks to avoid touching adjacent fields. The repeated MMEA0/MMEA1 layouts suggest multiple MMHUB EA decoder instances with parallel register schemas.

Risks:

- Manual edits are high risk: a wrong mask or shift silently programs the wrong hardware bits.
- Many fields are patterned but not identical; copy/paste validation should compare names, bit widths, and offsets.
- Full-width masks such as `0x80000000L`, `0xFFFFFFFFL`, and high-nibble fields rely on correct integer width/sign behavior in consumers.
- This chunk begins and ends mid-file, so header guards, includes, earlier MMEA0 definitions, and later MMEA1 IO definitions are not visible.

Study notes:

- Treat this as generated hardware-description data.
- Learn the naming convention: `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.
- For field updates, expected usage is mask-clear plus shifted value insertion.
- Useful audit targets are consistency between MMEA0 and MMEA1 mirrored blocks, and between `_SHIFT` offsets and `_MASK` bit ranges.
