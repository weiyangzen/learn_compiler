# Chunk Research: chunk_be9ede91c5de_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 14193-16557

## Scope

This chunk is a generated-style C preprocessor section from the AMD MMHUB 9.4.1 shift/mask register header. It contains register comments and `#define` constants only. There are no functions, structs, enums, includes, executable statements, or include-guard boundaries in this range.

The range defines 2,171 macros across 191 visible register names: 1,086 `__SHIFT` constants and 1,085 `_MASK` constants. The one-count imbalance is because the requested line range ends inside `MMEA2_IO_WR_CLI2GRP_MAP0`, after the `CID14_GROUP_MASK` definition and before the matching `CID15_GROUP_MASK` line. The API pattern is the normal AMD register-field contract: `REGISTER__FIELD__SHIFT` provides the low bit position, and `REGISTER__FIELD_MASK` provides the packed 32-bit field mask.

## APIs And Data Defined

The opening portion completes late `MMEA1` field metadata:

- `MMEA1_PERFCOUNTER_RSLT_CNTL` result-control fields for selecting a performance counter, start/stop trigger bytes, `ENABLE_ANY`, `CLEAR_ALL`, and `STOP_ALL_ON_SATURATE`.
- `MMEA1_EDC_CNT`, `MMEA1_EDC_CNT2`, and `MMEA1_EDC_CNT3` error-detection count fields for DRAM, GMI, IO, read-return/write-return tag memories, page memories, and `MAM_D0MEM` through `MAM_D3MEM`. These distinguish SEC, DED, and SED count fields depending on memory path.
- `MMEA1_DSM_CNTL`, `MMEA1_DSM_CNTLA`, `MMEA1_DSM_CNTL2`, and `MMEA1_DSM_CNTL2A` error-injection and DSM controls, including irritator data, single-write enables, error-inject enables, delay selection, and inject delay for DRAM/GMI/IO command/data/page memories.
- `MMEA1_CGTT_CLK_CTRL` clock-gating timing and override fields: on delay, off hysteresis, spare bitfields, low-power-state override, soft stall overrides, and soft overrides for write/read/return/register paths.
- `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, `MMEA1_MISC2`, and `MMEA1_ADDRDEC_SELECT` fields for EDC mode, error status clearing/reporting, arbitration/priority swaps, burst limits, and DRAM/GMI address-decoder channel ranges.

Most of the chunk is the `mmhub_ea_mmeadec2` address block for `MMEA2`. It defines the second MMEA address decoder's DRAM, GMI, address-normalization, address-decode, and IO field layouts:

- DRAM client routing and QoS registers: `MMEA2_DRAM_RD_CLI2GRP_MAP0/1`, `MMEA2_DRAM_WR_CLI2GRP_MAP0/1`, group-to-VC maps, lazy accumulation thresholds/timeouts, CAM depth and reorder limits, page-burst limits, aging coefficients, queuing coefficients, fixed priority coefficients, urgency coefficients/modes, and quantized priority thresholds.
- GMI equivalents for the same routing and QoS families, plus `MMEA2_GMI_RD_PRI_URGENCY_MASKING` and `MMEA2_GMI_WR_PRI_URGENCY_MASKING`, which expose one mask bit for each client ID 0-31.
- Address-normalization registers `MMEA2_ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, corresponding `LIMIT_ADDR` registers, offset registers for ranges 1/3/5, DRAM/GMI hole controls, non-power-of-two channel config, and DRAM/GMI global hash interleave controls.
- Address-decode configuration: `MMEA2_ADDRDEC_BANK_CFG`, `MMEA2_ADDRDEC_MISC_CFG`, DRAM/GMI address hash registers for banks 0-5, PC/PC2, CS0/CS1, and harvest-enable fields.
- Three repeated decoder instances, `MMEA2_ADDRDEC0`, `MMEA2_ADDRDEC1`, and `MMEA2_ADDRDEC2`, each with base-address fields for CS0-CS3 and SECCS0-SECCS3, address masks for CS01/CS23/SECCS01/SECCS23, address config and selector fields, bank5 selector fields, low/high column selectors, and row-memory selector fields.
- IO client routing starts at the end of the chunk: `MMEA2_IO_RD_CLI2GRP_MAP0/1` is complete, while `MMEA2_IO_WR_CLI2GRP_MAP0` is incomplete at the line boundary.

These macros are an exported source-level API for consumers that use token-pasting register helpers. Exact names such as `MMEA2_ADDRDEC1_COL_SEL_HI_CS23__COL15_MASK`, `MMEA2_GMI_RD_PRI_URGENCY_MASKING__CID31_MASK`, and `MMEA1_EDC_CNT2__MAM_D3MEM_DED_COUNT_MASK` are semantically significant.

## Control Flow

There is no local runtime control flow. This header section does not branch, loop, call functions, or access memory. Its constants influence driver behavior only when other C files compile them into register read/modify/write or decode expressions.

Typical consuming flow is:

1. MMHUB 9.4 driver code includes `mmhub_9_4_1_offset.h` for register addresses and `mmhub_9_4_1_sh_mask.h` for field positions/masks.
2. Helper macros such as `SOC15_REG_FIELD`, `REG_SET_FIELD`, or equivalent AMDGPU register helpers token-paste a register and field name into the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
3. Runtime code reads, writes, clears, or reports MMIO register state using the paired offset and field metadata.

Within this chunk, the field families describe hardware-controlled behavior for MMEA performance counters, RAS/EDC reporting and injection, clock-gating overrides, memory-routing QoS, address normalization, address hashing, chip-select decode, and per-client grouping/masking.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes. Its effect is contractual: it describes how MMHUB 9.4.1 hardware packs fields into 32-bit register values.

The represented hardware state includes:

- MMEA1 counter control, EDC count accumulation, error status flags, clear bits, fatal/uncorrectable error behavior, and DSM/error-injection controls.
- Clock-gating and low-power override state for MMEA1 paths.
- DRAM and GMI request routing, virtual-channel assignment, lazy accumulation policy, CAM depth/reorder behavior, burst limits, and priority scheduling coefficients.
- Per-client urgency masking for GMI read and write traffic.
- Address range validity, base/limit/offset values, interleave dimensions, destination fabric ID, hole handling, non-power-of-two channel spaces, and global hash interleave enables.
- Address decode topology for bank groups, row/column/bank selectors, chip-select enable/base/mask values, row-memory selection, channel bit selection, row-MSB inversion, hash XOR controls, and harvest force controls.
- IO read client grouping and the beginning of IO write client grouping.

Incorrect constants here would not directly corrupt process memory in this header, but consumers could program or decode the wrong hardware bits. In this chunk that could affect memory address routing, chip-select decode, QoS priority, clock/power behavior, RAS accounting, error injection, or error-status clearing.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` includes both `mmhub/mmhub_9_4_1_offset.h` and `mmhub/mmhub_9_4_1_sh_mask.h`; visible users rely on `SOC15_REG_FIELD` for MMEA EDC/status tables.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` supplies matching register address and base-index macros. This chunk supplies only field shifts and masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies defaults for many register names in this family, including address-normalization and IO client-map defaults, but defaults are not defined in this chunk.
- AMDGPU SOC15 register helper macros are required to turn these macro names into usable bit extraction and field-setting expressions.
- Sibling MMHUB generated headers, including `mmhub_1_7_sh_mask.h` and other MMHUB 9.x files, contain similar MMEA field families. They are useful for comparison, but this file is the MMHUB 9.4.1-specific hardware contract.

## Risks And Invariants

- Numeric fidelity is the critical invariant. A one-bit shift or mask error can silently target a neighboring hardware field while compiling cleanly.
- Macro spelling is API. Token-pasting users depend on exact register and field names; renaming or normalizing suffixes such as `DRAMRD`, `GMIWR`, `SECCS`, `CS01`, `CS23`, `RD`, `WR`, or `CIDn` would break consumers or select the wrong field.
- Shift/mask pairs must remain consistent. A field's mask must cover the bit range implied by its shift and width.
- Repeated families must stay aligned. The `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` blocks are nearly identical; generation drift in only one decoder instance would be hard to detect from compilation alone.
- Dense CID layouts are especially sensitive. Client map registers use packed 2-bit fields, while urgency masks use one bit per CID; missing or displaced entries alter every higher client's routing or priority interpretation.
- Address decode fields are hardware-generation-specific. Reusing these MMHUB 9.4.1 masks with offsets or defaults from another generation can produce valid C that programs an invalid hardware contract.
- Boundary truncation matters for chunk consumers: this report's range intentionally excludes `MMEA2_IO_WR_CLI2GRP_MAP0__CID15_GROUP_MASK` at line 16558, so this chunk alone does not contain the complete register definition.

## Unresolved Cross-Chunk References

- Lines before 14193 contain the preceding `MMEA1_PERFCOUNTER1_CFG` field definitions. This chunk starts at `MMEA1_PERFCOUNTER_RSLT_CNTL`, so the full MMEA1 performance-counter family requires the previous chunk.
- Earlier chunks also contain preceding MMEA1 register groups and any file-level include guards, license text, includes, and generation comments.
- The `mmhub_ea_mmeadec2` address block begins at line 14486 in this chunk, but equivalent earlier/later address blocks and surrounding MMEA register families are outside this line range.
- The line range ends inside `MMEA2_IO_WR_CLI2GRP_MAP0`; line 16558 completes the missing `CID15_GROUP_MASK`, and line 16559 begins `MMEA2_IO_WR_CLI2GRP_MAP1`.
- Runtime programming paths, register offsets, reset defaults, and hardware documentation that give legal value ranges or sequencing requirements are outside this chunk.
