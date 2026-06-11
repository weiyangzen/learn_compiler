## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`

Partial chunk of an AMD GPU MMHUB 9.1 register shift/mask header. It contains C preprocessor constants defining bit positions and masks for 32-bit MMHUB hardware registers, used by driver code to compose, extract, or update MMIO register fields safely.

Purpose: provide ABI/hardware-facing register field metadata for MMHUB blocks, especially `DAGB0` and `MMEA0`, with the chunk beginning in the middle of earlier definitions and ending partway through `MMEA1` definitions. Each register field generally appears as paired macros:
`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Important symbols/configuration:
- `DAGB0_*`: controls and status fields for DAGB write/read arbitration, credits, FIFO state, pending client activity, performance counters, and reserved registers.
  - Examples: `DAGB0_WR_CNTL_MISC`, `DAGB0_WR_TLB_CREDIT`, `DAGB0_CNTL_MISC`, `DAGB0_CNTL_MISC2`, `DAGB0_PERFCOUNTER*_CFG`.
- `MMEA0_DRAM_*`: DRAM client-to-group maps, group-to-VC maps, lazy delays, CAM depth/reorder limits, priority aging/queuing/fixed/urgency controls, priority quantization thresholds, and page burst limits.
- `MMEA0_ADDRNORM_*`: address normalization base/limit/offset/hole controls, including interleave channel/socket/die fields and base/limit address fields.
- `MMEA0_ADDRDEC*`: address decode configuration for chip-select ranges, masks, address layout, bank/column/row/rank-machine selection, secondary CS variants, and DRAM hash/harvest controls.
- `MMEA0_IO_*`: IO-side read/write client maps, combine flush timers, group burst limits, priority controls, urgency masks for CIDs 0-31, and quantization thresholds.
- `MMEA0_SDP_*`: SDP arbitration, final burst limits, VC read-only flags, priorities, tag/credit reserves, request controls.
- `MMEA0_EDC_*`, `MMEA0_DSM_*`: error detection/correction counters, modes, status, and error-injection/test controls.
- `MMEA0_CGTT_CLK_CTRL`: clock-gating/timing override fields.
- `MMEA1_DRAM_RD_CLI2GRP_MAP0`: visible start of a repeated MMEA1 register set, truncated mid-mask.

Dependencies: no functions, types, includes, or runtime dependencies are visible in this chunk. Its dependency surface is purely macro-based; consumers must pair these masks/shifts with register address definitions from another header/source.

Integration role: this header is likely included by AMDGPU/MMHUB initialization, tuning, diagnostics, power-management, or debug paths that write hardware registers. The constants are hardware contract data: field widths and locations must match silicon documentation exactly.

Risks:
- Any incorrect shift or mask silently writes the wrong hardware bits, which can corrupt memory routing, arbitration, address decoding, clock gating, or error handling.
- Many fields are duplicated across read/write, DRAM/IO/GMI, CS01/CS23, and MMEA0/MMEA1 patterns; copy/paste drift is a realistic maintenance risk.
- Reserved fields such as `DAGB0_RESERVE0` through `DAGB0_RESERVE101` expose full-width masks but should not be casually written unless the corresponding register semantics are known.
- Error-injection controls like `MMEA0_DSM_CNTL*` and EDC bypass/mode fields are sensitive and should be gated carefully in production code.
- Address normalization/decode masks directly affect physical address mapping and interleaving; misuse can cause severe memory access failures.

Study notes:
- Read macro names structurally: block/register/field, then apply `value << SHIFT` and `MASK` for field packing.
- Watch repeated layout patterns: 2-bit CID group maps, 3-bit group priority coefficients, 4-bit selectors, 8-bit thresholds, and full 32-bit CID urgency masks.
- This chunk is data, not behavior; understanding requires locating callers that use these macros with MMIO read/write helpers and matching address definitions.
