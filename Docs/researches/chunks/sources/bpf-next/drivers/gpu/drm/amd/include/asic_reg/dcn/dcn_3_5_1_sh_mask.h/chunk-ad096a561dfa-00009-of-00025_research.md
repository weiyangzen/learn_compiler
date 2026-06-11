## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated hardware-description header for AMD DCN 3.5.1 display blocks. It provides only preprocessor constants, mostly paired `__SHIFT` and `__MASK` macros, encoding register field layouts for MMIO programming. The visible slice covers replicated pipeline instances and performance-monitor blocks rather than logic.

Important symbol groups:
- `DC_PERFMON11/12/13_*`: perf counter/perf monitor control, state, counter value, interrupt status/ack, and read-select fields. These are hardware-facing profiling/telemetry definitions.
- `DPP_TOP2/3_*`: display pipe processor top-level control, soft reset, CRC control/value, and host-read throttling fields.
- `CNVC_CFG2/3_*` and `CNVC_CUR2/3_*`: conversion/surface-format, color keyer, alpha LUT, CSC, degamma/realpha, and cursor register fields for per-pipe CNVC blocks.
- `DSCL2/3_*`: scaler coefficient RAM, tap counts, scale ratios/init values, overscan, recout/MPC sizes, line-buffer layout, memory power control/status, and output-buffer control.
- `CM2/3_*`: color-management post-CSC, gamut remap, gamma-correction LUT/RAM region programming, bias/coef format, HDR multiplier, and memory power fields.
- `FMT0_*`: formatter clamp, dynamic expansion, pixel encoding/subsampling, and dithering/bit-depth control fields; this chunk ends mid-definition.

Dependencies and integration role:
- No functions, structs, or includes are visible here; the chunk is purely a macro namespace.
- The naming scheme implies coupling to matching register-offset headers and to driver code that assembles register values by shifting/masking fields, but those consumers are not shown in this chunk.
- This file is hardware ABI relevant: every constant is part of the software-to-register contract for specific ASIC blocks and pipe instances.

Risks:
- Heavy repetition across instance numbers (`2`, `3`, `11`, `12`, `13`) makes wrong-instance use an obvious maintenance hazard.
- The header appears generated; manual edits would be brittle and easy to desynchronize from the underlying register spec.
- Many fields expose `*_UPDATE_PENDING`, reset, power-state, and interrupt ack/status bits. Misuse in consumers would cause sequencing bugs that are hard to debug because the header itself provides no semantics beyond bit layout.
- Similar families such as `RAMA_*` vs `RAMB_*`, or `PRE_*` vs `POST_*`, are easy to confuse during study or review.

Study notes:
- Read this as a register map fragment, not as algorithmic code.
- The dominant pattern is `BLOCK_INSTANCE_REGISTER__FIELD__SHIFT/MASK`; learning one family makes the rest predictable.
- The replicated `2` and `3` suffixes suggest per-display-pipe duplication; compare only same-family names when tracing usage.
- For later research, track where these macros feed register write helpers and where paired address definitions for the same register names live.
