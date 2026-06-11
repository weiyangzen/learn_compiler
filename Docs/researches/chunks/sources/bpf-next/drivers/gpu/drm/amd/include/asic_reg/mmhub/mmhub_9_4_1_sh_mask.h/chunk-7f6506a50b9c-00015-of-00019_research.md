## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a partial view of an AMDGPU MMHUB 9.4.1 register bitfield mask/shift header. It contains only C preprocessor definitions: no functions, structs, includes, or executable logic are visible. The chunk begins mid-definition and ends mid-`MMEA6_DRAM_WR_CAM_CNTL` block, so both boundaries are incomplete.

Purpose: provide symbolic `__SHIFT` and `_MASK` constants for programming memory hub address decode, arbitration, priority, error, performance, and clock-gating registers. The visible region completes a large `MMEA5` register block and starts `addressBlock: mmhub_ea_mmeadec6` for `MMEA6`.

Important symbol families:
- `MMEA5_ADDRNORM_*`: base/limit/offset registers for address normalization ranges 0-5, DRAM/GMI holes, NP2 channel config, and global hash interleave controls.
- `MMEA5_ADDRDEC*`: address decoder configuration for DRAM/GMI, including bank masks, channel/rank/chip-select masks, hash controls, harvest enable, chip-select base/mask/config/select/column/rank-map fields for decoders 0-2.
- `MMEA5_*_CLI2GRP_MAP*`, `*_GRP2VC_MAP`, `*_PRI_*`, `*_QUANT_PRI*`: client-to-priority-group mapping and priority policy fields for DRAM/GMI/IO read/write paths.
- `MMEA5_SDP_*`: SDP arbitration, priority, tag/credit reserve, request control, and virtual-channel configuration.
- `MMEA5_PERFCOUNTER*`, `MMEA5_LATENCY_SAMPLING`: performance counter selection/results and latency sampler filters.
- `MMEA5_EDC_*`, `MMEA5_DSM_*`, `MMEA5_ERR_STATUS`: error detection/correction counts, diagnostic/error injection controls, and error status bits.
- `MMEA5_CGTT_CLK_CTRL`, `MMEA5_MISC*`: clock-gating, arbitration behavior, link-manager, early write return, and miscellaneous control bits.
- `MMEA6_DRAM_*`: start of the next MMEA block, defining DRAM read/write client-group maps, group-to-VC maps, lazy request accumulation, and CAM control fields.

Dependencies are implicit: this header is meant to be paired with register address definitions elsewhere and consumed by low-level AMDGPU MMIO code that shifts and masks register values. The naming convention is regular: each field has a `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` pair, enabling callers to encode/decode bitfields without hard-coded constants.

Integration role: this is ABI/binary-tooling-relevant hardware interface source. The constants must match the ASIC register specification exactly; changing them changes how the driver programs hardware registers. The repeated `MMEA5`/`MMEA6` patterns suggest generated or spec-derived content rather than hand-authored logic.

Risks:
- Manual edits are high risk because many fields are repetitive and differ only by index, path, or bit position.
- Several masks use high bits such as `0x80000000L`; consumers should use appropriate unsigned-width operations when composing values.
- Because the chunk is partial, missing neighboring address definitions, include guards, and earlier/later register blocks cannot be assessed.
- Truncated boundary text means this chunk alone is not enough to validate syntactic completeness of the header.

Study notes: read this as a register map, not algorithmic code. Group related macros by prefix (`ADDRNORM`, `ADDRDEC`, `SDP`, `EDC`, `DSM`, `IO`, `DRAM`, `GMI`) and verify any use site against both the mask and shift. For field extraction, the expected pattern is mask then shift; for writes, shift then mask.
