## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GFX 7.2 shader/graphics blocks. It defines only preprocessor constants, mostly `*_MASK` and `*__SHIFT` pairs, used by driver code to pack, unpack, and test hardware register fields without hard-coded bit arithmetic.

Important visible symbol groups:

- `CGTS_CU*_...`: repeated per-CU clock-gating/test-status controls for `CU0` through `CU15`, covering subblocks such as `SP0`, `SP1`, `LDS`, `SQ`, `TA`, `SQC`, `TD`, and `TCP`. Fields follow a regular low/high halfword pattern: first unit at bits `0..11`, second unit at bits `16..27`, with override and busy override bits.
- `CGTT_*_CLK_CTRL`: clock control definitions for `SPI`, `PC`, `BCI`, `SQ`, `SQG`, `SX`, `TCC`, `TCA`, and `TCS`, including `ON_DELAY`, `OFF_HYSTERESIS`, soft/core/register override bits, and reserved ranges.
- `SPI_*`: shader processor interpolator/program interface fields: wave lifetime limits/status, debug busy flags, trap screen base/mask registers, shader program base/resource/user-data registers for stages `PS`, `VS`, `GS`, `ES`, `HS`, `LS`, plus export/scoreboard/GDS/CSQ fields.
- `SQ_*`: shader queue fields for configuration, cache invalidation, performance counters, thread trace buffer/mode/status/token formats, wave debug state, instruction encoding formats, buffer/image/sampler resource descriptors, flat scratch, indirect debug access, command fields, and interrupt word formats.
- `SX_*`, `TCC_*`, `TCA_*`, `TCS_*`, `TA_*`, `TD_*`, `TCP_*`: export, texture/cache, texture address/data, and texture cache processor control/status/performance/debug fields.
- Instruction format masks are visible for encodings such as `SQ_SOP2`, `SQ_SOP1`, `SQ_SOPC`, `SQ_SOPK`, `SQ_SOPP`, `SQ_VOP1`, `SQ_VOP2`, `SQ_VOP3_*`, `SQ_VOPC`, `SQ_VINTRP`, `SQ_MUBUF_*`, `SQ_MTBUF_*`, `SQ_MIMG_*`, `SQ_FLAT_*`, `SQ_DS_*`, and `SQ_EXP_*`.

Dependencies are implicit C preprocessor use only. The header does not include functions, types, includes, or inline helpers in this chunk. Consumers are expected to combine these masks and shifts with register read/write helpers elsewhere.

Integration role: this file is a hardware ABI map between the AMD DRM driver and GFX 7.2 register layouts. Any code programming shader stages, performance counters, cache controls, thread tracing, trap/debug state, or texture/cache blocks can depend on these exact bit positions.

Risks:

- Values are hardware-contract constants; incorrect edits can silently corrupt register programming.
- The file is highly repetitive, so manual changes are error-prone, especially across CU-indexed and counter-indexed groups.
- Some visible names contain typos or reserved labels, e.g. `UNUNSED`, `Unused`, and `RESERVED`; consumers may depend on the exact macro spelling.
- The chunk begins mid-definition and ends mid-symbol (`TC_CFG_L1_L`), so file guards, includes, comments, and adjacent register definitions are not visible here.

Study notes: treat this as data, not logic. The main pattern is `REGISTER__FIELD_MASK` plus `REGISTER__FIELD__SHIFT`. For understanding usage, search consumers for the full register prefix, not individual generic field names like `DATA_MASK` or `BUSY_MASK`.
