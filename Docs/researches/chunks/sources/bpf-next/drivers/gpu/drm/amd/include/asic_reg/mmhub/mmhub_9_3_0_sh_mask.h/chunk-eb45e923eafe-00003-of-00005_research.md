## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB 9.3.0 register field header. It defines C preprocessor constants for bit shifts and masks used to pack, unpack, or update 32-bit MMHUB register fields. The visible range covers the tail of `MMEA0` priority/arbiter/error/perf definitions and a large part of the equivalent `MMEA1` register field set.

Important symbol patterns:

- Every register field uses paired macros:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
- Constants are raw integral literals, usually 32-bit masks with `L` suffix.
- Repeated `CID0`-`CID31` macros map client IDs into groups or urgency masks.
- `GROUP0`-`GROUP3` fields configure arbitration priority, aging, queuing, fixed priority, urgency, lazy request accumulation, CAM depth, reorder limits, and quantum thresholds.
- `VC0`-`VC7` fields configure virtual-channel mapping, reserved tags, reserved credits, and read-only VC behavior.
- Address normalization and decode fields include `ADDRNORM_*`, `ADDRDEC_*`, `BASE_ADDR`, `LIMIT_ADDR`, `ADDR_MASK`, column/row/bank selectors, chip-select enable fields, hash controls, DRAM hole controls, and interleave controls.
- Diagnostics/performance/error macros include `PERFCOUNTER_*`, `LATENCY_SAMPLING`, `EDC_CNT`, `EDC_MODE`, `ERR_STATUS`, and DSM error-injection controls.

Dependencies are purely preprocessor-level. This chunk includes no types, functions, includes, or conditional compilation. Consumers are expected to combine these masks and shifts with register read/write helpers elsewhere in the AMD DRM driver. The file is ABI/binary-tooling relevant because these constants encode hardware register layout; changing any value changes how the driver programs MMHUB hardware.

Integration role: this header is a register-description layer for lower-level GPU initialization, memory-controller/MMHUB setup, arbitration tuning, address decoding, performance counter setup, error reporting, and diagnostic injection paths. The visible `MMEA0` and `MMEA1` blocks are highly parallel, suggesting multiple MMHUB memory engine/arbitration instances with near-identical register layouts.

Risks:

- The chunk starts mid-definition (`MASK__CID5_MASK_MASK`) and ends mid-definition (`MMEA1_DSM_CNTL__WRET_TAGMEM_DSM_`), so this is not a complete parseable view.
- Because these are generated constants, manual edits are high risk; a single incorrect shift or mask can corrupt unrelated register fields.
- Many masks occupy high bits, e.g. `0x80000000L`; code using signed `long` assumptions or non-32-bit masking could behave unexpectedly across tooling.
- Repetition across `MMEA0`/`MMEA1`, read/write, DRAM/IO/GMI, and CS01/CS23 blocks makes copy-paste drift hard to spot.
- Empty comment markers such as `//MMEA0_DSM_CNTLB` and `//MMEA1_DSM_CNTL2B` appear without visible field macros in this chunk; consumers must not assume every named register has fields here.

Study notes:

- Read macro names right to left: register name, field name, then whether the macro is a shift or mask.
- For field extraction, use `(value & FIELD_MASK) >> FIELD__SHIFT`; for field insertion, shift first and mask to avoid bleeding into adjacent fields.
- The repeating layouts are useful anchors: `CLI2GRP_MAP0/1` packs 16 two-bit client group fields per register; priority coefficient registers pack four three-bit group fields; quantum threshold registers pack four eight-bit thresholds.
- Address decode sections are denser and more hardware-sensitive than arbitration sections; `BASE_ADDR`, `ADDR_MASK`, column/row/bank select, and hash macros should be treated as direct hardware layout definitions, not policy values.
